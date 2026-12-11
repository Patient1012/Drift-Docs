# Error handling and diagnostics

Drift reports lexical, syntax, semantic, and runtime errors. The language does
not currently have exception-handling syntax.

> **Status:** Structured diagnostics are **Implemented** in the reference
> interpreter and native compiler. Recoverable errors and user-defined
> exceptions are **Planned**. See
> [implementation status](../Compiler/implementation-status.md).

## Diagnostics

A Drift diagnostic identifies the source file, line, column, and an explanatory
message:

```text
examples/broken.drf:3:12: error: Undefined variable 'missing'.
```

The reference implementations use diagnostics for:

- **Lexical errors** — invalid characters, unterminated strings or character
  literals, and unterminated block comments.
- **Syntax errors** — malformed declarations, missing semicolons, missing
  braces, and unexpected tokens.
- **Semantic errors** — undefined names, type mismatches, duplicate functions,
  constant reassignment, invalid entry-point declarations, and unsupported
  constructs in the native compiler.
- **Runtime errors** — division by zero in the interpreter, out-of-range
  coercion, invalid function returns, and invalid format arguments.

Toolchain failures in the native compiler include the relevant command and its
output instead of inventing a source location.

## Error Handling

Drift has a try catch system which is quite unique, there are no exceptions so you have to crash the program yourself.
try will literally try to complete a statement, if it fails catch will prevent the program from crashing and do something.
else will be done if the statement that is tried does not fail.
```
bool isInt() {
  str name = "hello";
  i32 n = 5;
  try(name = name + n;) {
    catch return false;
    else {
      return true;
    }
  }
}
```
try statements are done at runtime.

## Common errors

| Error | Cause | Correction |
| --- | --- | --- |
| `Undefined variable 'x'` | The name is misspelled or out of scope. | Declare the variable or fix the name. |
| `Expected ';'` | A statement is missing a semicolon. | Add the semicolon. |
| `if condition must be a boolean` | An integer or other value was used as a condition. | Use a comparison such as `x != 0`. |
| `Cannot assign to a constant` | Assignment targeted a `const`. | Use a mutable variable or remove the assignment. |
| `Cannot assign value of type ...` | The value's type does not match the declaration. | Use a value of the matching type. The planned `expression as Type` conversion is not available yet; see [type conversions](type-conversions.md). |
| `Division by zero` | Runtime division or remainder by zero in the interpreter. | Check the divisor before dividing. |
| `Expected a type` | A declaration omitted its explicit type. | Write the type, such as `i32` or `str`. |

## Compile-time and runtime failures

Some errors are detected before execution; others depend on runtime values.

```drift
i32 x = 5;
f32 y = x; // intended to be a type error
```

The native compiler rejects this during semantic analysis. The interpreter
currently coerces the value, which is an implementation deviation. See
[type conversions](type-conversions.md).

```drift
i32 divisor = 0;
i32 result = 10 / divisor; // runtime failure in the interpreter
```

The native compiler does not insert a division-by-zero check; native behaviour
for integer division by zero is undefined. This difference is documented in
[compile time and runtime](../Compiler/compile-time-and-runtime.md).

## Writing robust code

Until error handling is designed, use explicit checks:

```drift
i32 safeDivide(i32 numerator, i32 denominator)
{
    if (denominator == 0)
    {
        return 0;
    }

    return numerator / denominator;
}
```

The example defines a fallback value rather than claiming that the language has
exceptions or an optional type.

## Related pages

- [Compile time and runtime](../Compiler/compile-time-and-runtime.md)
- [Type conversions](type-conversions.md)
- [Implementation status](../Compiler/implementation-status.md)
