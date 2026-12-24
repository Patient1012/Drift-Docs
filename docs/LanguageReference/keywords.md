# Keywords and reserved words

Keywords are lowercase and cannot be used as ordinary identifiers. The list
below is based on the shared Drift lexer.

> **Status:** The listed words are reserved by the current frontends. Some are
> reserved but not yet parsed; they are marked **Planned** or **Unspecified**
> below.

## Declarations and types

| Word | Purpose | Status |
| --- | --- | --- |
| `var` | Mutable variable declaration. | Implemented |
| `const` | Immutable constant declaration. | Implemented |
| `i8`, `i16`, `i32` | Signed integer types. | Implemented |
| `i64` | 64-bit signed integer type. | Lexed but **not implemented** in the parser ("not supported yet") |
| `ui8`, `ui16`, `ui32` | Unsigned integer types. | Implemented |
| `ui64` | 64-bit unsigned integer type. | Not in the lexer; not implemented |
| `f16`, `f32`, `f64` | Signed floating-point types. | Implemented |
| `uf16`, `uf32`, `uf64` | Unsigned floating-point types. | Lexed but semantics are **Unspecified** |
| `bool` | Boolean type. | Implemented |
| `char` | Character type. | Implemented |
| `str` | UTF-8 string type. | Implemented in interpreter; unavailable in native compiler |
| `str16` | UTF-16 string type. | Planned; not recognised by the current lexer |
| `void` | No return value. | Implemented |
| `struct` | Struct type declaration. | Implemented in native compiler |

## Control flow

| Word | Purpose | Status |
| --- | --- | --- |
| `if` | Conditional branch. | Implemented |
| `elif` | Else-if branch. | Implemented |
| `else` | Final branch. | Implemented |
| `while` | Conditional loop. | Implemented |
| `for` | Counting loop. | Lexed; parser support exists but feature status varies |
| `switch` | Multi-way branch. | Reserved; **Planned** |
| `case` | Switch label in the older draft syntax. | Reserved; **Planned** |
| `do` | Do-while loop. | Reserved; **Planned** |
| `break` | Loop exit. | Reserved; **Planned** |
| `return` | Return from a function. | Implemented |
| `defer` | Deferred cleanup on scope exit. | Implemented in native compiler |

## Builtins

| Word | Purpose | Status |
| --- | --- | --- |
| `free(x)` | Deallocate a heap-owned value. | Implemented in native compiler |
| `move(x)` | Transfer ownership of a heap-owned value. | Implemented in native compiler |

## Conversion operator

| Word | Purpose | Status |
| --- | --- | --- |
| `as` | Explicit conversion in the planned `expression as Type` syntax. | Planned; not recognised by the current lexers |

The planned `as` operator follows Rust-style spelling. Neither reference lexer
reserves it today, so do not rely on it as a keyword in current code. See
[type conversions](type-conversions.md).

## Modules

| Word | Purpose | Status |
| --- | --- | --- |
| `import` | Declare a standard-library module dependency. | Implemented in native compiler (`import("std.io");`); not part of Spec v0.1 |

`import("std.io");` appears before function declarations in native-compiler
programs and exposes `io.print(str)` and `io.println(str)`. See
[program structure](program-structure.md) and
[native compiler runtime](../Compiler/runtime.md).

## Input and output

| Word | Purpose | Status |
| --- | --- | --- |
| `println` | Print a line. | Implemented in interpreter |
| `readln` | Read a line of input. | Reserved; **Planned** |

`println` is a statement keyword in the current frontend, not an ordinary
library function. It accepts a format string and values; see
[input and output](input-output.md).

## Literals

| Word | Purpose | Status |
| --- | --- | --- |
| `true` | Boolean true. | Implemented |
| `false` | Boolean false. | Implemented |

## Words that are not keywords

The following words are discussed in the documentation but are **not**
recognised as keywords by the current lexer:

- `null` — used by the proposed nullable-type syntax; see
  [nullable types](../Types/nullable.md).
- `union`, `enum` — proposed data-structure syntax; see
  [unions](../DataStructures/unions.md) and [enums](../DataStructures/enums.md).
- `hash` — proposed hash-map type; see
  [hash maps](../DataStructures/hash-maps.md).
- `foreach`, `in` — proposed hash-map iteration keywords.
- `print`, `read` — proposed I/O built-ins in the specification. The bare words
  are not reserved and are not implemented; the native compiler provides the
  qualified `io.print(str)` through `import("std.io");`.
- `main` — not a keyword. It is special only as the entry-point name.
- `list`, `matrix` — documentation terms, not established type keywords.

Because these words are not reserved, using one as an identifier may be
accepted by the lexer. That does not mean the corresponding feature exists.

## Naming conventions

Keyword spelling is fixed and lowercase. Type names follow the spelling shown
above: `ui32`, not `u32`; `f64`, not `float64`. Identifiers are case-sensitive,
so `Var` is an identifier, not the `var` keyword.
