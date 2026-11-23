# Implementation status

This page records what the reference implementations currently support. It is a
snapshot, not a promise. The language specification remains authoritative for
intended behaviour.

> **Evidence:** Interpreter statuses were checked against its source and by
> running the examples in this repository. Native-compiler statuses are based on
> its documented supported subset and verified example table; the local checkout
> used for this review did not contain the native compiler's source, so those
> rows remain subject to source-level verification. Not every row has been
> executed end to end. Rows whose behaviour is not confirmed against the
> specification are marked **Verification needed** in the notes.

## Columns

- **Design source** indicates where the feature is described: the version 0.1
  specification, a design note in this documentation, or nowhere.
- **Interpreter** and **Native compiler** use the documentation status labels
  from [the status guide](../status.md).

Status labels:

- **Implemented** — available and backed by source, tests, or a verified example.
- **Experimental** — implemented but likely to change.
- **Planned** — designed but not implemented.
- **Unspecified** — behaviour has not been formally established.
- **Deprecated** — being phased out.

## Syntax and lexical structure

| Feature | Design source | Interpreter | Native compiler | Notes |
| --- | --- | --- | --- | --- |
| `.drf` source files | Spec v0.1 | Implemented | Implemented | Both implementations read source files. |
| `//` line comments | Spec v0.1 | Implemented | Implemented | |
| `/* ... */` block comments | Spec v0.1 | Implemented | Implemented | Unterminated block comments are errors; nesting is Unspecified. |
| Semicolon-terminated statements | Spec v0.1 | Implemented | Implemented | |
| Brace-delimited blocks | Spec v0.1 | Implemented | Implemented | |
| Decimal integer literals | Spec v0.1 | Implemented | Implemented | No hex, octal, binary, exponents, or separators. |
| Simple decimal float literals | Spec v0.1 | Implemented | Implemented | `123`, `1.5`; no exponent form. |
| String literals and escapes | Spec v0.1 | Implemented | Planned | Native compiler rejects string values and literals. |
| Character literals and escapes | Spec v0.1 | Implemented | Implemented | Unicode representation needs verification. |
| Boolean literals `true`/`false` | Spec v0.1 | Implemented | Implemented | |
| `null` literal | Design note | Unspecified | Unspecified | Not recognised by the lexer; nullable design is incomplete. |
| Identifiers | Spec v0.1 | Implemented | Implemented | ASCII recommended; Unicode rules Unspecified. |
| Keywords and reserved words | Spec v0.1 | Implemented | Implemented | Some are reserved but unparsed; see [keywords](../LanguageReference/keywords.md). |
| `as` (planned cast operator) | Design note | Planned | Planned | Used in the planned `expression as Type` syntax; not reserved by current lexers. |

## Types

| Feature | Design source | Interpreter | Native compiler | Notes |
| --- | --- | --- | --- | --- |
| `i8`, `i16`, `i32`, `i64` | Spec v0.1 | Implemented | Implemented | Overflow semantics Unspecified. |
| `ui8`, `ui16`, `ui32`, `ui64` | Spec v0.1 | Implemented | Implemented | Unsigned spelling is `ui`, not `u`. |
| `f16`, `f32`, `f64` | Spec v0.1 | Implemented | Implemented | Native `f16` may be emulated by the target. |
| `uf16`, `uf32`, `uf64` | Spec v0.1 (names only) | Unspecified | Unspecified | Names are accepted, but "unsigned float" semantics are not defined. |
| `bool` | Spec v0.1 | Implemented | Implemented | Conditions must be boolean. |
| `char` | Spec v0.1 | Implemented | Implemented | Encoding and Unicode model need verification. |
| `str` | Spec v0.1 | Implemented | Planned | Native compiler maps the type but rejects values. |
| `str16` | Spec v0.1 | Planned | Planned | Not recognised by the current lexer. |
| `void` | Spec v0.1 | Implemented | Implemented | Return type only. |
| Nullable types (`?`) | Design note | Unspecified | Unspecified | Not in Spec v0.1; not implemented. |
| Heap types (`!`) | Design note | Unspecified | Unspecified | Not in Spec v0.1; not implemented. |
| Pointer types | Not documented | Unspecified | Unspecified | No pointer syntax or operators. |

## Declarations, functions, and entry point

| Feature | Design source | Interpreter | Native compiler | Notes |
| --- | --- | --- | --- | --- |
| `var` declarations | Spec v0.1 | Implemented | Implemented | Explicit type required. |
| Bare typed declarations (`i32 x = 0;`) | Spec v0.1 | Implemented | Implemented | Also mutable in both implementations. |
| `const` declarations | Spec v0.1 | Implemented | Implemented | Initializer required; reassignment rejected. |
| Assignment | Spec v0.1 | Implemented | Implemented | Type checking differs. |
| Function declarations | Spec v0.1 | Implemented | Implemented | Explicit return and parameter types. |
| Parameters | Spec v0.1 | Implemented | Implemented | Interpreter binds arguments but does not fully type-check them; native checks types. |
| Return statements | Spec v0.1 | Implemented | Implemented | Native return-path check is conservative. |
| Recursion | Spec v0.1 | Implemented | Implemented | |
| Forward function calls | Implementation | Implemented | Implemented | Functions are registered before execution/generation. |
| Case-insensitive `main` | Spec v0.1 | Implemented | Implemented | Entry-point rules differ; see [program structure](../LanguageReference/program-structure.md). |
| Top-level statements | Spec v0.1 (partial) | Implemented | Planned | Native compiler rejects them; language status Unspecified. |
| Global variables | Not documented | Implemented | Unspecified | Native compiler rejects them; not a portable language feature. |
| Function overloading | Not documented | Unspecified | Unspecified | Native compiler rejects duplicate names. |
| Nested functions and closures | Not documented | Unspecified | Unspecified | Native compiler rejects nested functions. |
| First-class functions | Not documented | Unspecified | Unspecified | Functions are not values. |

## Operators and expressions

| Feature | Design source | Interpreter | Native compiler | Notes |
| --- | --- | --- | --- | --- |
| Arithmetic `+ - * / %` | Spec v0.1 | Implemented | Implemented | Integer overflow and division by zero are Unspecified. |
| Unary `-` | Spec v0.1 (implied) | Implemented | Implemented | |
| Unary `!` for `bool` | Implementation | Implemented | Implemented | Not the same as the `!` heap suffix. |
| Comparisons `== != < <= > >=` | Spec v0.1 | Implemented | Implemented | Result is `bool`. |
| Parenthesised expressions | Spec v0.1 | Implemented | Implemented | |
| Operator precedence | Not formally specified | Implemented | Implemented | The documented table reflects the shared parser. |
| Logical AND/OR operators | Not documented | Unspecified | Unspecified | Not parsed; use nested `if`. |
| Bitwise operators | Not documented | Unspecified | Unspecified | Not recognised. |
| Compound assignment (`+=` etc.) | Not documented | Unspecified | Unspecified | Not recognised. |
| Increment/decrement (`++`, `--`) | Not documented | Unspecified | Unspecified | Not recognised; the draft `for` sketch uses `i++`. |
| String concatenation with `+` | Not documented | Experimental | Planned | Interpreter supports it; specification does not. |
| Explicit `as` casts (`expression as Type`) | Spec v0.1 (future) + design note | Planned | Planned | Rust-style postfix spelling is planned; conversion rules remain Unspecified. Neither frontend lexes or parses `as`. |
| Implicit conversion rules | Spec v0.1 | Experimental | Implemented | The native compiler enforces no general conversions but adapts numeric literals; the interpreter coerces some numeric values. Deviation needs verification. |

## Control flow

| Feature | Design source | Interpreter | Native compiler | Notes |
| --- | --- | --- | --- | --- |
| `if` | Spec v0.1 | Implemented | Implemented | Condition must be `bool`. |
| `elif` | Spec v0.1 | Implemented | Implemented | Drift uses `elif`, not `else if`. |
| `else` | Spec v0.1 | Implemented | Implemented | |
| `while` | Spec v0.1 | Implemented | Implemented | Condition must be `bool`. |
| `switch` | Design note + Spec sketch | Planned | Planned | Conflict between `->` arms and C-style `case`; unparsed. |
| `for` | Spec v0.1 (draft) | Planned | Planned | Reserved but unparsed; draft sketch is not valid current Drift. |
| `do` | Not documented | Planned | Planned | Reserved but unparsed. |
| `break` | Not documented | Planned | Planned | Reserved but unparsed. |
| `continue` | Not documented | Unspecified | Unspecified | Not reserved. |

## Data structures

| Feature | Design source | Interpreter | Native compiler | Notes |
| --- | --- | --- | --- | --- |
| Fixed-size arrays | Spec v0.1 | Planned | Planned | Interpreter AST/runtime nodes exist but are unreachable from source; native rejects arrays. |
| Array indexing and assignment | Spec v0.1 | Planned | Planned | Syntax is not verified; interpreter's parser path is unreachable. |
| Dynamic arrays (`[!]`) | Design note | Unspecified | Unspecified | Not in Spec v0.1; not implemented. |
| Structs | Spec v0.1 | Planned | Planned | No `struct` token or implementation. |
| Unions | Not documented | Unspecified | Unspecified | No syntax or semantics. |
| Enums | Spec v0.1 (future) | Planned | Planned | No `enum` token or implementation. |
| Hash maps (`hash<...>`) | Spec v0.1 | Planned | Planned | The canonical name is `hash`, not `map`. |
| `foreach` iteration | Spec v0.1 | Planned | Planned | `foreach` and `in` are not lexed. |
| Lists | Not documented | Unspecified | Unspecified | No language or library list type. |
| Matrices | Spec v0.1 (heading only) | Planned | Planned | No syntax or operations defined. |
| Array bounds checking | Not documented | Unspecified | Unspecified | Interpreter runtime array checks are incomplete; native arrays unsupported. |

## Memory and conversions

| Feature | Design source | Interpreter | Native compiler | Notes |
| --- | --- | --- | --- | --- |
| Block and function scope | Spec v0.1 | Implemented | Implemented | Interpreter uses environment chains; native uses stack frames and scopes. |
| Heap allocation with `!` | Design note | Unspecified | Unspecified | Not implemented; ownership and lifetime undefined. |
| Deallocation and ownership | Not documented | Unspecified | Unspecified | No manual or automatic mechanism defined. |
| Value returns | Spec v0.1 | Implemented | Implemented | Scalar values. |
| Pointer or aggregate returns | Not documented | Unspecified | Unspecified | No established semantics. |
| Integer overflow behaviour | Not documented | Unspecified | Unspecified | Interpreter checks numeric coercion on assignment; native wraps; language rule missing. |
| Division/remainder by zero | Not documented | Unspecified | Unspecified | Interpreter errors; native integer behaviour is undefined and float behaviour is IEEE. |

## Input, output, and errors

| Feature | Design source | Interpreter | Native compiler | Notes |
| --- | --- | --- | --- | --- |
| `println` | Spec v0.1 | Implemented | Planned | Native compiler rejects I/O. |
| Format specifiers | Spec v0.1 | Implemented | Planned | `%i`, `%d`, `%f`, `%s`, `%c`, `%b`, `%v`, `%%`. |
| `print` | Spec v0.1 | Planned | Planned | Not implemented; not reserved. |
| `readln` | Spec v0.1 | Planned | Planned | Reserved but unparsed. |
| `read` | Spec v0.1 | Planned | Planned | Not reserved or implemented. |
| String interpolation | Not documented | Unspecified | Unspecified | No syntax; use format specifiers. |
| Source-located diagnostics | Spec v0.1 | Implemented | Implemented | `file:line:column: error: message`. |
| Recoverable errors and user exceptions | Spec v0.1 (future) | Planned | Planned | No syntax or semantics. |

## Language and tooling roadmap

| Feature | Design source | Interpreter | Native compiler | Notes |
| --- | --- | --- | --- | --- |
| Modules, packages, imports | Spec v0.1 (future) | Planned | Planned | No multi-file compilation. |
| Standard library | Project roadmap | Planned | Planned | No standard library is available. |
| Generics | Spec v0.1 (future) | Planned | Planned | The proposed `hash<...>` would need generic rules. |
| Pattern matching | Spec v0.1 (future) | Planned | Planned | |
| Interfaces and classes | Spec v0.1 (future) | Planned | Planned | |
| Tree-sitter support | Spec v0.1 (future) | Planned | Planned | Tooling is outside the language implementations. |
| Zed extension | Spec v0.1 (future) | Planned | Planned | |
| C interoperability / FFI | Not documented | Unspecified | Unspecified | No calling convention or external declarations. |
| Guaranteed constant folding | Not documented | Unspecified | Unspecified | Optimization may fold, but it is not a language promise. |

## How to read a row

A row can contain different statuses because the implementations cover
different subsets. For example:

- `str` is implemented in the interpreter but not in the native compiler.
- Top-level statements are implemented in the interpreter and rejected by the
  native compiler.
- Fixed arrays are planned in both, but the interpreter has unreachable
  internal support.

When a feature is marked **Unspecified**, the documentation does not know what
the language intends. When it is **Planned**, the design exists but the feature
is unavailable. Neither status means "safe to use".

## Verification checklist

Before changing a status to **Implemented**, confirm that:

1. The syntax is accepted from source, not just present in an internal class.
2. The behaviour is covered by a test or a verified example.
3. The specification does not contradict the implementation.
4. The interpreter and native compiler differences are documented.

## Related pages

- [Documentation status guide](../status.md)
- [Reference compiler architecture](architecture.md)
- [Compile time and runtime](compile-time-and-runtime.md)
- [Program structure](../LanguageReference/program-structure.md)
