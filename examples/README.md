# Examples

These examples are written in Drift, not C or C++. They use only syntax that the
reference interpreter currently accepts unless a file says otherwise.

This repository does not bundle a compiler or interpreter. Run the examples with
a Drift implementation available in your environment. The native compiler
supports a smaller subset than the interpreter; in particular, it does not
support `println` or strings.

| File | Demonstrates | Implementation |
| --- | --- | --- |
| `hello.drf` | A minimal `main` function and `println`. | Interpreter |
| `fibonacci.drf` | Functions, parameters, return values, recursion, and formatted output. | Interpreter |
| `return42.drf` | A minimal native-compatible entry point and return value. | Native compiler |

## Notes

- The examples use explicit types and semicolons.
- Comments explain the purpose of each example rather than restating every line.
- `fibonacci.drf` is intentionally small; it demonstrates recursion, not an
  efficient algorithm.
- Examples for planned features such as arrays, structs, hash maps, nullable
  types, heap allocation, and `as` casts are not provided because those features
  cannot be run today. Their documentation pages contain clearly marked syntax
  sketches instead.

## Related documentation

- [Hello, World](../docs/GettingStarted/hello-world.md)
- [Functions](../docs/LanguageReference/functions.md)
- [Program structure](../docs/LanguageReference/program-structure.md)
- [Implementation status](../docs/Compiler/implementation-status.md)
