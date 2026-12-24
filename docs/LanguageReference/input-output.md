# Input and output

Drift's specification defines `println`, `print`, `readln`, and `read`. The
reference interpreter implements `println` and format specifiers. The other
operations are not yet implemented.

> **Status:** Interpreter `println` and its format specifiers are
> **Implemented**; interpreter `print`, `readln`, and `read` are **Planned**.
> The native compiler implements `io.print(str)` and `io.println(str)` via
> `import("std.io")` on Linux x86-64, without format specifiers. See
> [implementation status](../Compiler/implementation-status.md) and
> [native compiler runtime](../Compiler/runtime.md).

## `println`

`println` prints its arguments followed by a newline:

```drift
println("Hello, World!");
println(42);
```

With a format string, the first argument contains specifiers and the remaining
arguments supply values:

```drift
println("%s scored %i points (100%%)", "Noah", 42);
```

### Format specifiers

| Specifier | Meaning |
| --- | --- |
| `%i`, `%d` | Integer |
| `%f` | Float or integer as a decimal |
| `%s` | String |
| `%c` | Character |
| `%b` | Boolean (`true` or `false`) |
| `%v` | Any value using its default representation |
| `%%` | A literal percent sign |

A specifier must receive an argument of the matching type. Missing arguments,
extra arguments, invalid types, unknown specifiers, and a trailing `%` are
runtime errors in the interpreter.

Format specifiers are output formatting. They are **not** string interpolation.
Drift has no established interpolation syntax such as `"value: {x}"`.

## `print`

The specification says `print` writes a value without a trailing newline:

```drift
print("Loading...");
```

> **Status:** **Planned**. The current lexer does not reserve `print`, and the
> interpreter does not implement it.

## `readln`

The specification says `readln` reads an entire line of input, including
whitespace, until Enter is pressed:

```drift
str userInput = readln();
```

> **Status:** **Planned**. `readln` is reserved by the lexer, but the parser
> does not implement it.

## `read`

The specification says `read` reads input until whitespace and does not include
the whitespace:

```drift
str word = read();
```

> **Status:** **Planned**. `read` is not reserved by the current lexer and is
> not implemented.

## Native compiler: `std.io`

The native compiler does not implement the interpreter's builtin `println`,
`print`, `readln`, or `read` calls. Instead, it supports an `io` module imported
with `import("std.io");`, which exports exactly two functions:

| Function | Behaviour |
| --- | --- |
| `io.println(str text)` | Writes `text` followed by a newline to stdout. |
| `io.print(str text)` | Writes `text` to stdout without a trailing newline. |

```drift
import("std.io");

void main() {
    io.println("Hello, world!");
    io.print("Enter something: ");
}
```

Both functions take exactly one `str` and do **not** accept format specifiers
or variadic arguments. String arguments are borrowed, NUL-terminated literals;
the runtime does not allocate, modify, or free them. A failed stdout write
terminates the process with a diagnostic on stderr and a non-zero exit status.

> **Status:** **Implemented** for Linux x86-64 and verified end to end. macOS
> and Windows runtime linking is not implemented, so `import("std.io")` on
> those targets reports an unsupported-OS diagnostic. The `std.io` import
> syntax is a native-compiler feature and is not yet part of Spec v0.1. See
> [native compiler runtime](../Compiler/runtime.md).

Programs that do not call `std.io` link without any Drift runtime objects and
can still communicate through their exit code; see
[program structure](../LanguageReference/program-structure.md).

## Related pages

- [Strings](../Types/strings.md)
- [Program structure](../LanguageReference/program-structure.md)
- [Implementation status](../Compiler/implementation-status.md)
