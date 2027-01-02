# expr

Pure-Lin **safe expression and rule engine** with a bounded lexer, Pratt precedence parser, Flat Arena AST (`NodeId = I32`), stack bytecode compiler, and bounded VM.

纯 Lin 实现的**安全表达式与规则引擎**：有界词法器 → Pratt 优先级解析器 → 扁平 Arena AST（`NodeId = I32`）→ 栈式字节码编译器 → 有界 VM。

[English](#english) | [简体中文](README.zh-CN.md)

---

## English

### Features

- **Full safe pipeline**: lexer -> Pratt precedence parser -> Flat Arena AST (`NodeId = I32`) -> stack bytecode compiler -> bounded stack VM. AST nodes live in one `List[AstNode]` and link only by integer indices (no recursive value enums).
- **Dynamic values**: `ExprValue` = `Null | Bool(Bool) | Int(I64) | Float(F64) | Str(String) | Arr(List[ExprValue]) | Obj(Map[String, ExprValue])` with deep structural `Eq`.
- **Safe expression syntax**:
  - Literals: `null`, `true`, `false`, integers, floats (including scientific notation), single/double-quoted strings with escapes (`\n \r \t \b \f \0 \" \' \\ \/ \uXXXX` including surrogate pairs), array literals `[...]`, object literals `{key: value}`.
  - Variables from `Env`, member access `obj.key`, index access `arr[i]` / `obj["key"]` / UTF-8 code point string index `s[i]`.
  - Ternary `cond ? a : b`, logical short-circuit `&&` / `||` / `!`, comparisons `== != < <= > >= in`.
  - Arithmetic `+ - * / %` and unary `-` with checked integer overflow and strict zero-divisor checks.
  - Built-ins: `len`, `lower`, `upper`, `trim`, `startsWith`, `endsWith`, `contains`, `abs`, `min`, `max`, `int`, `float`, `str`.
  - Explicit whitelisted host pure functions via `Map[String, HostFn]` (`HostFn = (List[ExprValue]) -> ExprValue ! ExprError`).
- **Hard budgets (`ExprLimits`)**: every limit returns `.Err(.LimitExceeded)` immediately; division by zero returns `.Err(.DivByZero)`; integer overflow returns `.Err(.Runtime)`, never panics.
- **Compile once, evaluate many**: `Program` is immutable and read-only shareable across coroutines; `Program.Eval` and `Program.EvalWithFuncs` use only local VM state (no globals, no locks, no shared mutable buffers).
- **Zero dependencies, zero `unsafe`, zero FFI**: pure Lin only.

### Installation

```toml
[dependencies]
"lin-community/expr" = ">=0.1.6"
```

Or with the CLI: `lin add lin-community/expr --as expr`, then:

```lin
import expr
```

### Quick Start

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

	// One-line convenience:
	match expr.Eval("user.age >= minAge && user.role in roles && startsWith(lower(trim(user.name)), \"alice\")", env) {
		.Ok(v) => Println(v.ToString())
		.Err(e) => Println("error: " + e.ToString())
	}

	// Compile once, evaluate many times (lock-free shared Program):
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

Host pure function example:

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

### Syntax and Semantics

Precedence from lowest to highest:

| Level | Operators / forms | Associativity |
| :---: | :--- | :--- |
| 1 | `cond ? a : b` | right |
| 2 | `\|\|` (short-circuit, Bool only) | left |
| 3 | `&&` (short-circuit, Bool only) | left |
| 4 | `== !=` (deep equality, cross-type `false`) | left |
| 5 | `< <= > >= in` (numeric or Str ordering; `in` over Arr/Obj/Str) | left |
| 6 | `+ -` (`+` also concatenates Str) | left |
| 7 | `* / %` | left |
| 8 | unary `- !` | right |
| 9 | `.member`, `[index]`, function call `name(...)` | left |

Semantics highlights:

- **Numbers**: `Int`/`Float` mixed arithmetic and ordering promote to `Float`. `Int` operations use checked add/sub/mul; division/remainder by `0` returns `.DivByZero`, and `I64.MIN / -1` returns `.Runtime`. Float results must stay finite; float overflow returns `.Runtime` and float division/remainder by `0.0` returns `.DivByZero`. `%` uses truncation toward zero.
- **Equality**: strict by variant (`1 == 1.0` is `false`); arrays and objects compare deeply; `1.0 == 1.0` compares IEEE values.
- **`in`**: `x in arr` deep membership, `"key" in obj` key presence, `"sub" in str` substring test.
- **Indexing**: arrays require non-negative `Int` in range; objects require `Str` key; strings index by Unicode code point and return a single-character `Str`.
- **Member access**: `obj.key` requires `Obj`; a missing key returns `.Runtime`.
- **Strings**: `len(str)` counts UTF-8 bytes; `lower` / `upper` are ASCII case conversion; `trim` trims ASCII whitespace.
- **`str(v)`**: deterministic formatting; top-level `Str` is returned raw, nested strings are quoted/escaped, object keys are sorted.

Built-ins:

| Built-in | Arity | Behavior |
| :--- | :---: | :--- |
| `len(x)` | 1 | byte length of `Str`, item count of `Arr` / `Obj` |
| `lower(s)`, `upper(s)` | 1 | ASCII lowercase / uppercase of `Str` |
| `trim(s)` | 1 | trims ASCII whitespace |
| `startsWith(s, p)`, `endsWith(s, p)` | 2 | prefix / suffix test on `Str` |
| `contains(hay, needle)` | 2 | substring / array membership / object key presence |
| `abs(x)` | 1 | checked `I64` or `F64` absolute value (`abs(I64.MIN)` is `.Runtime`) |
| `min(a, b)`, `max(a, b)` | 2 | numeric min/max (Int+Int -> Int, mixed -> Float) |
| `int(x)` | 1 | converts Int/Float/Bool/Str; parse/range failures are `.Runtime` |
| `float(x)` | 1 | converts Int/Float/Bool/Str; non-finite results are `.Runtime` |
| `str(x)` | 1 | deterministic bounded formatting of any `ExprValue` |

### Public API

- Compilation:
  - `Compile(src: String) -> Program ! ExprError`
  - `CompileWithLimits(src: String, limits: ExprLimits) -> Program ! ExprError`
- Evaluation:
  - `Program.Eval(self, env: Env) -> ExprValue ! ExprError`
  - `Program.EvalWithFuncs(self, env: Env, funcs: Map[String, HostFn]) -> ExprValue ! ExprError`
  - `Eval(src: String, env: Env) -> ExprValue ! ExprError`
- Types and options:
  - `Env = Map[String, ExprValue]`, `ExprValue` (`Null | Bool | Int | Float | Str | Arr | Obj`)
  - `ExprLimits` (`Default()`), `ExprError`, `ExprErrorKind` (`Syntax | TypeMismatch | UnknownIdent | UnknownFunc | DivByZero | LimitExceeded | Runtime`)
  - `HostFn = (List[ExprValue]) -> ExprValue ! ExprError`

### Limits and Security

| Limit | Default | Enforced at |
| :--- | :---: | :--- |
| `maxExprBytes` | `16384` | before lexing (source UTF-8 bytes) |
| `maxTokens` | `2048` | lexer, per token excluding EOF |
| `maxAstDepth` | `64` | parser nesting and computed Flat Arena node depth |
| `maxInstructions` | `4096` | compiler before emitting each instruction |
| `maxSteps` | `10000` | VM before each instruction dispatch |
| `maxStack` | `256` | VM before each operand stack push |
| `maxStringBytes` | `65536` | string literals, concatenation, and string-producing built-ins |

Invalid limit values (any `<= 0`) or exceeding any budget return `.LimitExceeded`; division by zero returns `.DivByZero`; integer overflow and non-finite float arithmetic return `.Runtime`. The language has no loops, assignment, IO, network, regular expressions, reflection, or dynamic evaluation; host functions must be passed explicitly via `funcs: Map[String, HostFn]` to `Program.EvalWithFuncs`.

### Source Layout

```text
src/
  errors.lin        # ExprErrorKind, ExprError, ToString
  limits.lin        # ExprLimits defaults + validation
  value.lin         # ExprValue, Env, deep equality, bounded formatting
  lexer.lin         # bounded lexer, string escapes, token budget
  ast.lin           # Flat Arena AST (NodeId = I32), NodeKind, AstOp
  parser.lin        # Pratt precedence parser, paren/unary/ternary/call/array/object
  bytecode.lin      # BcOp, Builtin, Instr, Program, compiler
  eval_ops.lin      # checked arithmetic, comparisons, in, indexing
  builtins.lin      # built-in pure functions with maxStringBytes checks
  host.lin          # HostFn type signature
  vm.lin            # bounded stack VM, step/stack limits
  expr.lin          # public Compile / CompileWithLimits / Eval / Program methods
  expr_test.lin                # Layer 1 functional tests
  adversarial_test.lin         # Layer 2 adversarial budgets / errors
  differential_test.lin        # Layer 3 tree-walk differential (300 fixed-seed cases)
  stress_test.lin              # Layer 3 6-coroutine race + 10k iteration stress
  expr_bench_test.lin          # Layer 4 @Bench (4 cases, b.Keep sink)
```

### Testing and Benchmarks

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache -v --race .
lin bench . --samples 5 --time 200ms
```

### Performance Benchmarks

Environment: official **Lin 0.22.0-rc.1** (`aarch64-macos`, `0 unsafe`), command:

```bash
lin bench . --opt speed --samples 5 --time 200ms
```

| Benchmark | Baseline (`0.1.3`) | Optimized (`0.1.4`) | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchEvalComplexAclRule` | `2.7 us` (`671 B / 7a`) | **`1.2 us`** | **`2.25×`** | **`164.9 MB/s`** | **`9 B`** | **`1`** |
| `BenchEvalSimpleRule` | `927.5 ns` (`543 B / 3a`) | **`471.2 ns`** | **`1.97×`** | - | **`0 B`** | **`0`** |
| `BenchEvalWithHostFn` | `1.5 us` (`491 B / 3a`) | **`978.8 ns`** | **`1.53×`** | - | **`61 B`** | **`2`** |
| `BenchCompileRule` | `7.4 us` (`6.1 KB / 24a`) | **`5.8 us`** | **`1.28×`** | **`9.8 MB/s`** | **`4.6 KB`** | **`8`** |

**Optimization note (honest measurement, no checks skipped)**: every compile/evaluation still enforces all hard budgets (`maxExprBytes`, `maxTokens`, `maxAstDepth`, `maxInstructions`, `maxSteps`, `maxStack`, `maxStringBytes`), checked arithmetic, and strict type checks with zero global state and zero `unsafe`. `0.1.4` eliminates per-eval heap allocations via an inline 16-slot stack with lazy overflow spill, direct 1/2-arity built-in dispatch (`CallBuiltin1`/`CallBuiltin2`), optional host-function map avoidance in `Program.Eval`, per-eval local 2-slot variable caching, flat `Ast.childPool` storage, zero-alloc inline integer/unescaped-string lexing, and short-string stack case conversion.

### Known Limitations

- **No loops, assignment, user-defined functions, closures, IO, networking, regex, or dynamic eval**: only the documented expression grammar, built-ins, and explicitly whitelisted host functions are available.
- **No integer literal `-9223372036854775808`**: the lexer parses unsigned integer tokens as `I64`, so write `I64.MIN` as `(-9223372036854775807 - 1)`.
- **Strict cross-type equality**: `1 == 1.0` is `false`; mixed numeric comparison/arithmetic uses `Float` promotion.
- **Finite floats only**: float literals, conversions, and arithmetic reject non-finite results with `.Syntax`/`.Runtime` respectively; float division or remainder by `0.0` is `.DivByZero`.
- **Object keys are strings**: object indexing with a non-string returns `.TypeMismatch`; missing keys/members return `.Runtime`.
- **Host function budgets**: `maxStringBytes` is enforced on engine-created strings; callers remain responsible for keeping large trusted `Env` values and host function outputs within their own limits. Host functions run synchronously with no VM step interruption.
- **Program immutability is by API**: `Program` internals are private and read-only shareable; callers must likewise treat shared `Env` / `funcs` maps as read-only during concurrent evaluation.
- **Formatting depth cap**: `str(v)` and `ToString` recursively format nested arrays/objects up to depth 32; deeper caller-built values return `.LimitExceeded`.

### License

Apache-2.0
