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
| `i8`, `i16`, `i32`, `i64` | Signed integer types. | Implemented |
| `ui8`, `ui16`, `ui32`, `ui64` | Unsigned integer types. | Implemented |
| `f16`, `f32`, `f64` | Signed floating-point types. | Implemented |
| `uf16`, `uf32`, `uf64` | Unsigned floating-point types. | Implemented (semantics need verification) |
| `bool` | Boolean type. | Implemented |
| `char` | Character type. | Implemented |
| `str` | UTF-8 string type. | Implemented in interpreter; unavailable in native compiler |
| `str16` | UTF-16 string type. | Planned; not recognised by the current lexer |
| `void` | No return value. | Implemented |

## Control flow

| Word | Purpose | Status |
| --- | --- | --- |
| `if` | Conditional branch. | Implemented |
| `elif` | Else-if branch. | Implemented |
| `else` | Final branch. | Implemented |
| `while` | Conditional loop. | Implemented |
| `switch` | Multi-way branch. | Reserved; **Planned** |
| `case` | Switch label in the older draft syntax. | Reserved; **Planned** |
| `for` | Counting loop. | Reserved; **Planned** |
| `do` | Do-while loop. | Reserved; **Planned** |
| `break` | Loop exit. | Reserved; **Planned** |
| `return` | Return from a function. | Implemented |

## Conversion operator

| Word | Purpose | Status |
| --- | --- | --- |
| `as` | Explicit conversion in the planned `expression as Type` syntax. | Planned; not recognised by the current lexers |

The planned `as` operator follows Rust-style spelling. Neither reference lexer
reserves it today, so do not rely on it as a keyword in current code. See
[type conversions](type-conversions.md).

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
- `struct`, `union`, `enum` — proposed data-structure syntax; see
  [structs](../DataStructures/structs.md), [unions](../DataStructures/unions.md),
  and [enums](../DataStructures/enums.md).
- `hash` — proposed hash-map type; see
  [hash maps](../DataStructures/hash-maps.md).
- `foreach`, `in` — proposed hash-map iteration keywords.
- `print`, `read` — proposed I/O built-ins in the specification. They are not
  reserved and are not implemented.
- `main` — not a keyword. It is special only as the entry-point name.
- `list`, `matrix` — documentation terms, not established type keywords.

Because these words are not reserved, using one as an identifier may be
accepted by the lexer. That does not mean the corresponding feature exists.

## Naming conventions

Keyword spelling is fixed and lowercase. Type names follow the spelling shown
above: `ui32`, not `u32`; `f64`, not `float64`. Identifiers are case-sensitive,
so `Var` is an identifier, not the `var` keyword.
