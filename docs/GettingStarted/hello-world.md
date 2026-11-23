# Hello, World

A minimal Drift program is a function declaration:

```drift
void main()
{
    println("Hello, Drift!");
}
```

> **Status:** Implemented in the reference interpreter. The native compiler
> does not yet support `println`; see
> [implementation status](../Compiler/implementation-status.md).

## What the example demonstrates

- `void` is the return type. It means the function does not return a value.
- `main` is the entry-point name. The reference interpreter matches it
  case-insensitively and runs a zero-parameter `main` automatically.
- Braces delimit the function body.
- Statements end with a semicolon.
- `println` writes its arguments followed by a newline. A string containing
  format specifiers can be followed by values:

  ```drift
  println("Hello, %s! You have %i messages.", "Noah", 3);
  ```

  Format specifiers are documented in
  [input and output](../LanguageReference/input-output.md). They are output
  formatting, not string interpolation.

## Running a program

This repository contains documentation and examples; it does not bundle a
compiler. Use a Drift implementation available in your environment. The
reference interpreter is the most suitable implementation for programs that use
`println`, strings, or top-level statements. The native compiler supports a
smaller, function-only subset and produces a native executable.

Because implementation availability is outside this repository, the examples
in these pages do not assume a particular command-line invocation. The
[examples README](../../examples/README.md) explains which features each
example uses.

## Common first mistakes

| Mistake | Why it fails |
| --- | --- |
| `main()` without a return type | Every function declaration needs an explicit return type, such as `void` or `i32`. |
| `if (x)` where `x` is an integer | Conditions must be `bool` in the current implementations. Use a comparison such as `x != 0`. |
| `println("value: " + x)` | String concatenation with a number is not an established conversion. Use a format specifier. |
| `i32 x` without a value | Current parsers require an initializer for scalar declarations. |
| `f32 y = someI32;` | The language intends no implicit conversions, even though the interpreter currently coerces numeric values in some declarations. The planned `as` conversion syntax is not implemented; see [type conversions](../LanguageReference/type-conversions.md). |

## Next steps

- [Basic syntax](../LanguageReference/syntax.md)
- [Variables](../LanguageReference/variables.md)
- [Functions](../LanguageReference/functions.md)
- [Program structure and the entry point](../LanguageReference/program-structure.md)
