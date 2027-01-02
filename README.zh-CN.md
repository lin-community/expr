# expr

纯 Lin 实现的**安全表达式与规则引擎**：有界词法器 → Pratt 优先级解析器 → 扁平 Arena AST（`NodeId = I32`）→ 栈式字节码编译器 → 有界 VM。

[English](README.md) | [简体中文](README.zh-CN.md)

## 简体中文

### 功能特性

- **完整安全管线**：词法器 → Pratt 优先级解析器 → 扁平 Arena AST（`NodeId = I32`）→ 栈式字节码编译器 → 有界栈式 VM。AST 节点存于单个 `List[AstNode]`，仅通过整数索引连接（无自递归值类型枚举）。
- **动态值**：`ExprValue` = `Null | Bool(Bool) | Int(I64) | Float(F64) | Str(String) | Arr(List[ExprValue]) | Obj(Map[String, ExprValue])`，实现深度结构相等 `Eq`。
- **安全表达式语法**：
  - 字面量：`null`、`true`、`false`、整数、浮点数（含科学计数法）、单/双引号字符串（支持 `\n \r \t \b \f \0 \" \' \\ \/ \uXXXX` 及代理对）、数组 `[...]`、对象 `{key: value}`。
  - 变量（来自 `Env`）、成员访问 `obj.key`、下标访问 `arr[i]` / `obj["key"]`、UTF-8 码点字符串下标 `s[i]`。
  - 三元 `cond ? a : b`、逻辑短路 `&&` / `||` / `!`、比较 `== != < <= > >= in`。
  - 算术 `+ - * / %` 与一元 `-`，整数溢出与除零/取模零全部结构化报错。
  - 内置函数：`len`、`lower`、`upper`、`trim`、`startsWith`、`endsWith`、`contains`、`abs`、`min`、`max`、`int`、`float`、`str`。
  - 显式白名单宿主纯函数 `Map[String, HostFn]`（`HostFn = (List[ExprValue]) -> ExprValue ! ExprError`）。
- **硬预算（`ExprLimits`）**：任何超限立即 `.Err(.LimitExceeded)`；除零返回 `.Err(.DivByZero)`；整数溢出返回 `.Err(.Runtime)`，绝不 panic。
- **一次编译、多次求值**：`Program` 不可变且可跨协程只读共享；`Program.Eval` / `Program.EvalWithFuncs` 仅使用局部 VM 状态（无全局变量、无锁、无共享可变缓冲）。
- **零外部依赖、零 `unsafe`、零 FFI**：纯 Lin 实现。

### 安装与导入

```toml
[dependencies]
"lin-community/expr" = ">=0.1.6"
```

或执行 `lin add lin-community/expr --as expr`，随后 `import expr`。

### 快速开始

```lin
import expr

pub fun Main() {
	let env: expr.Env = [
		"user": expr.ExprValue.Obj([
			"age": expr.ExprValue.Int(20),
			"role": expr.ExprValue.Str("editor"),
			"name": expr.ExprValue.Str("  Alice  ")
		]),
		"roles": expr.ExprValue.Arr([
			expr.ExprValue.Str("admin"),
			expr.ExprValue.Str("editor")
		]),
		"minAge": expr.ExprValue.Int(18)
	]
	match expr.Eval("user.age >= minAge && user.role in roles && startsWith(lower(trim(user.name)), \"alice\")", env) {
		.Ok(v) => Println(v.ToString())
		.Err(e) => Println("error: " + e.ToString())
	}
	let prog = match expr.Compile("user.age >= minAge ? upper(user.role) : \"denied\"") {
		.Ok(p) => p
		.Err(e) => {
			Println("compile error: " + e.ToString())
			return
		}
	}
	match prog.Eval(env) {
		.Ok(v) => Println(v.ToString())
		.Err(e) => Println("eval error: " + e.ToString())
	}
}
```

宿主纯函数示例：

```lin
import expr

let isAdmin: expr.HostFn = (args: List[expr.ExprValue]) => {
	if args.Len() != 1 {
		return .Err(expr.ExprError.New(.Runtime, "isAdmin expects 1 argument"))
	}
	match args[0] {
		.Str(role) => .Ok(expr.ExprValue.Bool(role == "admin"))
		_ => .Err(expr.ExprError.New(.TypeMismatch, "isAdmin expects Str"))
	}
}

let funcs: Map[String, expr.HostFn] = ["isAdmin": isAdmin]
let env: expr.Env = ["user": expr.ExprValue.Obj(["role": expr.ExprValue.Str("admin")])]
let prog = match expr.Compile("isAdmin(user.role) && user.role in [\"admin\", \"ops\"]") {
	.Ok(p) => p
	.Err(e) => {
		Println(e.ToString())
		return
	}
}
match prog.EvalWithFuncs(env, funcs) {
	.Ok(v) => Println(v.ToString())
	.Err(e) => Println(e.ToString())
}
```

### 语法与语义

优先级由低到高：

| 级别 | 运算符 / 形式 | 结合性 |
| :---: | :--- | :--- |
| 1 | `cond ? a : b` | 右结合 |
| 2 | `\|\|`（短路，仅 Bool） | 左结合 |
| 3 | `&&`（短路，仅 Bool） | 左结合 |
| 4 | `== !=`（深度相等，跨类型为 `false`） | 左结合 |
| 5 | `< <= > >= in`（数值或 Str 排序；`in` 支持 Arr/Obj/Str） | 左结合 |
| 6 | `+ -`（`+` 亦拼接 Str） | 左结合 |
| 7 | `* / %` | 左结合 |
| 8 | 一元 `- !` | 右结合 |
| 9 | `.member`、`[index]`、函数调用 `name(...)` | 左结合 |

- **数值**：`Int`/`Float` 混合算术与比较提升为 `Float`；整数使用 checked 加/减/乘；除以/取模 `0` 返回 `.DivByZero`，`I64.MIN / -1` 返回 `.Runtime`；浮点结果必须有限，浮点溢出返回 `.Runtime`，浮点除/模 `0.0` 返回 `.DivByZero`；`%` 向零截断。
- **相等**：按变体严格比较（`1 == 1.0` 为 `false`）；数组与对象深度比较。
- **`in`**：`x in arr` 深度成员判断、`"key" in obj` 键存在判断、`"sub" in str` 子串判断。
- **下标**：数组要求非负 `Int` 且不越界；对象要求 `Str` 键；字符串按 Unicode 码点索引并返回单字符 `Str`。
- **成员访问**：`obj.key` 仅支持 `Obj`；缺失键返回 `.Runtime`。
- **字符串**：`len(str)` 统计 UTF-8 字节数；`lower` / `upper` 为 ASCII 大小写转换；`trim` 去除 ASCII 空白。
- **`str(v)`**：确定性格式化；顶层 `Str` 原样返回，嵌套字符串加引号并转义，对象键排序输出。

内置函数：

| 内置函数 | 参数 | 行为 |
| :--- | :---: | :--- |
| `len(x)` | 1 | `Str` 字节长度，`Arr` / `Obj` 元素数量 |
| `lower(s)`, `upper(s)` | 1 | `Str` ASCII 小写 / 大写 |
| `trim(s)` | 1 | 去除 ASCII 空白 |
| `startsWith(s, p)`, `endsWith(s, p)` | 2 | `Str` 前缀 / 后缀判断 |
| `contains(hay, needle)` | 2 | 子串 / 数组成员 / 对象键判断 |
| `abs(x)` | 1 | checked `I64` 或 `F64` 绝对值（`abs(I64.MIN)` 为 `.Runtime`） |
| `min(a, b)`, `max(a, b)` | 2 | 数值最值（Int+Int → Int，混合 → Float） |
| `int(x)` | 1 | 转换 Int/Float/Bool/Str；解析/范围失败为 `.Runtime` |
| `float(x)` | 1 | 转换 Int/Float/Bool/Str；非有限结果为 `.Runtime` |
| `str(x)` | 1 | 任意 `ExprValue` 的有界确定性格式化 |

### 公开 API

- 编译：
  - `Compile(src: String) -> Program ! ExprError`
  - `CompileWithLimits(src: String, limits: ExprLimits) -> Program ! ExprError`
- 求值：
  - `Program.Eval(self, env: Env) -> ExprValue ! ExprError`
  - `Program.EvalWithFuncs(self, env: Env, funcs: Map[String, HostFn]) -> ExprValue ! ExprError`
  - `Eval(src: String, env: Env) -> ExprValue ! ExprError`
- 类型与配置：
  - `Env = Map[String, ExprValue]`、`ExprValue`（`Null | Bool | Int | Float | Str | Arr | Obj`）
  - `ExprLimits`（`Default()`）、`ExprError`、`ExprErrorKind`（`Syntax | TypeMismatch | UnknownIdent | UnknownFunc | DivByZero | LimitExceeded | Runtime`）
  - `HostFn = (List[ExprValue]) -> ExprValue ! ExprError`

### 预算上限与安全策略

| 上限 | 默认值 | 生效位置 |
| :--- | :---: | :--- |
| `maxExprBytes` | `16384` | 词法分析前（源码 UTF-8 字节数） |
| `maxTokens` | `2048` | 词法器，每个 token（不含 EOF） |
| `maxAstDepth` | `64` | 解析器嵌套深度与扁平 Arena 节点深度 |
| `maxInstructions` | `4096` | 编译器发射每条指令前 |
| `maxSteps` | `10000` | VM 每条指令执行前 |
| `maxStack` | `256` | VM 每次压入操作数栈前 |
| `maxStringBytes` | `65536` | 字符串字面量、拼接与产生字符串的内置函数 |

任何上限配置 `<= 0` 或超限均返回 `.LimitExceeded`；除零返回 `.DivByZero`；整数溢出与非有限浮点运算返回 `.Runtime`。语言无循环、赋值、IO、网络、正则、反射或动态求值；宿主函数必须通过 `Program.EvalWithFuncs` 传入显式白名单 `Map[String, HostFn]`。

### 源码布局

```text
src/
  errors.lin        # ExprErrorKind、ExprError、ToString
  limits.lin        # ExprLimits 默认值与校验
  value.lin         # ExprValue、Env、深度相等、有界格式化
  lexer.lin         # 有界词法器、字符串转义、token 预算
  ast.lin           # 扁平 Arena AST（NodeId = I32）、NodeKind、AstOp
  parser.lin        # Pratt 优先级解析器
  bytecode.lin      # BcOp、Builtin、Instr、Program 与编译器
  eval_ops.lin      # checked 算术、比较、in、下标
  builtins.lin      # 内置纯函数与 maxStringBytes 检查
  host.lin          # HostFn 类型签名
  vm.lin            # 有界栈式 VM、步数/栈上限
  expr.lin          # 公开 Compile / CompileWithLimits / Eval / Program 方法
  expr_test.lin                # Layer 1 功能测试
  adversarial_test.lin         # Layer 2 对抗预算与错误测试
  differential_test.lin        # Layer 3 树遍历对拍（300 固定种子随机表达式）
  stress_test.lin              # Layer 3 6 协程 --race + 万次迭代压测
  expr_bench_test.lin          # Layer 4 @Bench（4 个用例，b.Keep 防优化）
```

### 测试与基准

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache -v --race .
lin bench . --samples 5 --time 200ms
```

### 性能基准（Performance Benchmarks）

环境：官方 **Lin 0.22.0-rc.1**（`aarch64-macos`、`0 unsafe`），命令：

```bash
lin bench . --opt speed --samples 5 --time 200ms
```

| 基准用例 | 基线 (`0.1.3`) | 优化后 (`0.1.4`) | 加速比 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchEvalComplexAclRule` | `2.7 us` (`671 B / 7a`) | **`1.2 us`** | **`2.25×`** | **`164.9 MB/s`** | **`9 B`** | **`1`** |
| `BenchEvalSimpleRule` | `927.5 ns` (`543 B / 3a`) | **`471.2 ns`** | **`1.97×`** | - | **`0 B`** | **`0`** |
| `BenchEvalWithHostFn` | `1.5 us` (`491 B / 3a`) | **`978.8 ns`** | **`1.53×`** | - | **`61 B`** | **`2`** |
| `BenchCompileRule` | `7.4 us` (`6.1 KB / 24a`) | **`5.8 us`** | **`1.28×`** | **`9.8 MB/s`** | **`4.6 KB`** | **`8`** |

**优化说明（如实测量、未跳过任何校验）**：所有编译与求值路径仍完整执行预算校验、checked 算术与严格类型检查，零全局可变状态、零 `unsafe`。`0.1.4` 通过 16 槽栈上操作数栈（惰性溢出）、1/2 参内置函数零分配直调、免空宿主表分配、单次求值局部双槽变量缓存、扁平 `Ast.childPool`、无分配整数/无转义字符串词法分析及短串栈上大小写转换大幅降低了分配与延迟。

### Known Limitations（已知限制）

- **无循环、赋值、自定义函数、闭包、IO、网络、正则或动态求值**：仅支持文档化表达式语法、内置函数与显式白名单宿主函数。
- **不支持整数最小字面量 `-9223372036854775808`**：词法器按 `I64` 解析无符号整数 token，请写作 `(-9223372036854775807 - 1)`。
- **跨类型相等严格**：`1 == 1.0` 为 `false`；混合数值比较/算术提升为 `Float`。
- **仅有限浮点**：浮点字面量、转换与算术分别以 `.Syntax` / `.Runtime` 拒绝非有限值；浮点除/模 `0.0` 为 `.DivByZero`。
- **对象键必须为字符串**：非字符串对象下标返回 `.TypeMismatch`；缺失键/成员返回 `.Runtime`。
- **宿主函数预算**：`maxStringBytes` 约束引擎产生的字符串；调用方需自行保证可信 `Env` 值与宿主函数输出规模。宿主函数同步执行，VM 步数预算不会中断正在进行的主机调用。
- **`Program` 不可变靠 API 约定**：`Program` 内部字段私有且可只读共享；并发求值时调用方亦须将共享的 `Env` / `funcs` map 视为只读。
- **格式化深度上限**：`str(v)` 与 `ToString` 递归格式化嵌套数组/对象最多深度 32，超过返回 `.LimitExceeded`。

### 许可证

Apache-2.0
