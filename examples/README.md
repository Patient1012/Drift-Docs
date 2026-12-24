# Examples

These examples are written in Drift, not C or C++. They use only syntax that the
reference interpreter currently accepts unless a file says otherwise.

This repository does not bundle a compiler or interpreter. Run the examples with
a Drift implementation available in your environment. The native compiler
supports a smaller subset than the interpreter: it does not have the builtin
`println` or string values, but it supports string literals passed to
`io.print(str)` / `io.println(str)` via `import("std.io");` on Linux x86-64.

| File | Demonstrates | Implementation |
| --- | --- | --- |
| `hello.drf` | A minimal `main` function and `println`. | Interpreter |
| `fibonacci.drf` | Functions, parameters, return values, recursion, and formatted output. | Interpreter |
| `return42.drf` | A minimal native-compatible entry point and return value. | Native compiler |
| `std-io.drf` | Terminal output with `import("std.io");` (`io.print`, `io.println`). | Native compiler (Linux x86-64) |
| `struct.drf` | Struct declaration, field access, and field assignment. | Native compiler |
| `heap.drf` | Heap-owned scalar (`!`), `free()`, and `move()`. | Native compiler |
| `pointer.drf` | Pointer declaration, address-of (`&`), and dereference (`*`). | Native compiler |

## Notes

- The examples use explicit types and semicolons.
- Comments explain the purpose of each example rather than restating every line.
- `fibonacci.drf` is intentionally small; it demonstrates recursion, not an
  efficient algorithm.
- The native compiler supports a smaller subset than the interpreter; it uses
  `std.io` instead of builtin `println` and supports string literals only as
  borrowed `str` arguments.
- Examples for features that are still planned or unspecified (arrays, hash
  maps, nullable types, `as` casts) are not provided because those features
  cannot be run today. Their documentation pages contain clearly marked syntax
  sketches instead.

## Related documentation

- [Hello, World](../docs/GettingStarted/hello-world.md)
- [Functions](../docs/LanguageReference/functions.md)
- [Program structure](../docs/LanguageReference/program-structure.md)
- [Implementation status](../docs/Compiler/implementation-status.md)
