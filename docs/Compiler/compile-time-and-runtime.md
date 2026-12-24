# Compile time and runtime

Drift work happens in distinct phases. Some checks and transformations occur
before a program runs; other work depends on runtime values.

> **Status:** Phase separation and diagnostics are **Implemented** in the
> reference implementations. Constant folding is an implementation optimization,
> not a language guarantee.

## Phases

### Compile time

Before execution, an implementation typically performs:

1. **Lexing** — source text becomes tokens.
2. **Parsing** — tokens become an abstract syntax tree.
3. **Semantic analysis** — names, scopes, types, calls, constness, and supported
   constructs are checked.
4. **Code generation** — the native compiler emits x86-64 or ARM64 assembly and
   links a native executable with the assembler and a C compiler driver.

The interpreter performs lexing, parsing, and a limited semantic pass before it
starts executing statements. Its full semantic checking is less strict than the
native compiler's.

### Runtime

At runtime the program:

- Evaluates expressions that depend on runtime values.
- Calls functions and creates stack frames or environments.
- Reads and writes variables.
- Performs I/O such as `println`.
- Reports runtime errors such as division by zero in the interpreter.

In the native compiler, runtime support is opt-in: programs that do not call
standard-library functions link without any Drift runtime objects. Calling
`io.print` or `io.println` from `import("std.io")` compiles and links the C
`io` runtime component for the selected target OS. See
[native compiler runtime](runtime.md).

## What happens to `5 + 3`?

The old documentation said that `i32 sum = 5 + 3;` is always compiled to
`i32 sum = 8;`. That is too strong.

```drift
i32 sum = 5 + 3;
```

- The interpreter evaluates the addition when the declaration executes.
- The native compiler emits the expression and may constant-fold it during
  optimization.
- The language specification does not promise constant folding or guarantee
  when the addition is evaluated.

Constant folding is a compiler optimization. A program must not depend on it for
correctness or observable side effects.

## Variables force runtime evaluation

When an expression contains variables, its value generally cannot be known until
runtime:

```drift
i32 base = 5;
i32 result = base + 3;
```

The native compiler can sometimes propagate constants, but that is an
optimization. Semantically, `result` depends on the runtime value of `base`.

## `const` is not the same as compile-time evaluation

A `const` declaration is immutable:

```drift
const i32 limit = 10;
```

It does not necessarily mean that the initializer is evaluated at compile time.
The reference interpreter still evaluates it while running. The native compiler
may optimize it. See [constants](../LanguageReference/constants.md).

## Compile-time versus runtime errors

| Error | Usually detected at | Example |
| --- | --- | --- |
| Lexical error | Compile time | Unterminated string or block comment |
| Syntax error | Compile time | Missing semicolon or brace |
| Type mismatch | Compile time in the native compiler | Assigning an `i32` to an `f32` variable |
| Undefined name | Compile time in the native compiler | Using a variable before declaration |
| Constant reassignment | Compile time in the native compiler; runtime in the interpreter | Assigning to `const` |
| Unsupported construct | Compile time in the native compiler | Using `switch` or an array |
| Division by zero | Runtime in the interpreter; undefined in native code | Dividing by a runtime zero |
| Invalid format argument | Runtime in the interpreter | `%i` with a string |
| Out-of-range coercion | Runtime in the interpreter | Assigning a value too large for the target type |

The exact phase depends on the implementation. The native compiler rejects many
programs that the interpreter accepts.

## Implementation differences

The reference implementations intentionally differ in some areas:

| Behaviour | Interpreter | Native compiler |
| --- | --- | --- |
| Integer overflow | Checked conversion can report out-of-range values | Wraps in emitted machine code; no runtime overflow check |
| Integer division by zero | Runtime error | Undefined behaviour |
| Floating-point division by zero | Runtime error | IEEE infinity or NaN |
| `NaN != NaN` | True | True (unordered-not-equal lowering) |
| Out-of-range narrowing | Checked conversion | Follows emitted assembly operations |
| Array bounds | Not reachable from source | Arrays unsupported |
| Top-level statements | Supported | Rejected |
| Strings and output | `println` with format specifiers | String literals and `io.print(str)` / `io.println(str)` via `import("std.io")` on Linux x86-64; no format specifiers |

These are **implementation behaviours**, not established language semantics. The
"conversion" rows above describe the interpreter's numeric coercion on
assignment, not the planned `expression as Type` casts, which neither
implementation supports. See [implementation status](implementation-status.md)
and [type conversions](../LanguageReference/type-conversions.md).

## What is not compile-time evaluation

Drift does not document:

- Compile-time function execution.
- Compile-time I/O.
- Compile-time mutable state.
- Macros or a preprocessor.
- Reflection.
- Guaranteed constant propagation.

Do not design programs that assume any of these.

## Related pages

- [Reference compiler architecture](architecture.md)
- [Native compiler runtime](runtime.md)
- [Constants](../LanguageReference/constants.md)
- [Operators](../LanguageReference/operators.md)
- [Implementation status](implementation-status.md)
