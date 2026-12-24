# Strings

Drift's specification defines two string types: `str` (UTF-8) and `str16`
(UTF-16).

> **Status:** `str` is **Implemented** in the reference interpreter and
> **Implemented** in the native compiler for string literals and borrowed
> function parameters (Linux x86-64 runtime). Native `str` values have no
> length, indexing, or concatenation. `str16` is **Planned**. String
> interpolation is **Unspecified**. See
> [implementation status](../Compiler/implementation-status.md).

## String types

| Type | Encoding | Status |
| --- | --- | --- |
| `str` | UTF-8 | Implemented in interpreter; literals and borrowed parameters implemented in native compiler |
| `str16` | UTF-16 | Planned; not recognised by the current lexer |

The specification describes `str` as a UTF-8 string and `str16` as a UTF-16
string. The reference lexer currently recognises `str` but not `str16`. The
native compiler emits string literals as static, NUL-terminated byte sequences
and passes them to runtime functions as borrowed `str` parameters.

## String literals

Strings use double quotes:

```drift
var str name = "Drift";
println("Hello, %s!", name);
```

### Escape sequences

The reference interpreter recognises the following escapes in string and
character literals:

| Escape | Meaning |
| --- | --- |
| `\n` | Newline |
| `\r` | Carriage return |
| `\t` | Tab |
| `\0` | Null character |
| `\\` | Backslash |
| `\'` | Single quote |
| `\"` | Double quote |

```drift
str message = "first line\nsecond line";
str quoted = "She said, \"hello\".";
```

An unterminated string literal is a lexical error. Escape sequences beyond the
list above are **Unspecified**; do not assume C escapes such as `\x41` or
`\u1234` are supported.

## String values in the interpreter

The interpreter can:

- Store `str` values in variables and constants.
- Print strings with `println`.
- Use `%s` for string arguments and `%v` for default representation.
- Compare strings with `==` and `!=`.
- Concatenate strings with `+` (an implementation feature; see the note below).

```drift
str first = "Drift";
str second = " language";
str combined = first + second;
println("%s", combined);
```

> **Verification needed:** The specification lists arithmetic operators but does
> not explicitly define string concatenation with `+`. The interpreter supports
> it. Treat it as current implementation behaviour, not as a guaranteed language
> rule, until the specification documents it.

## Strings in the native compiler

The native compiler supports string literals as arguments to `str` parameters,
such as `io.print` and `io.println` from `import("std.io");`:

```drift
import("std.io");

void main() {
    io.println("Spaces, punctuation! 100% %s \"hi\"");
}
```

A native `str` is a static, NUL-terminated byte sequence in read-only data.
There is no explicit length, and the runtime borrows the pointer without
allocating, mutating, or freeing it. String variables, concatenation,
indexing, and comparisons are not implemented in the native compiler.
See [input and output](../LanguageReference/input-output.md) and
[native compiler runtime](../Compiler/runtime.md).

## String interpolation

String interpolation is **Unspecified**. Drift does not have an established
interpolation syntax. The documented way to combine text and values is
`println` with format specifiers:

```drift
println("%s scored %i points", name, score);
```

This is runtime output formatting, not interpolation. There is no established
`$"..."`, `f"..."`, or `{value}` interpolation form.

## Operations that are not established

The following are **Unspecified** and should not be assumed:

- Indexing a string (`text[0]`).
- Obtaining a string's length.
- Slicing or substring operations.
- Iterating over characters.
- Unicode normalization or grapheme handling.
- Mutable string modification.
- `str`/`str16` conversion; the planned `as` syntax does not define string
  conversions.
- Comparing different string types.
- A standard string library.

## Related pages

- [Character type](other-values.md#char)
- [Input and output](../LanguageReference/input-output.md)
- [Type conversions](../LanguageReference/type-conversions.md)
- [Implementation status](../Compiler/implementation-status.md)
