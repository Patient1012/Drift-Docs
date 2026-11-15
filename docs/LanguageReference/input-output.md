# Input and output

Drift's specification defines `println`, `print`, `readln`, and `read`. The
reference interpreter implements `println` and format specifiers. The other
operations are not yet implemented.

> **Status:** `println` and its format specifiers are **Implemented** in the
> interpreter. `print`, `readln`, and `read` are **Planned**. The native
> compiler does not support I/O. See
> [implementation status](../Compiler/implementation-status.md).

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

## Native compiler

The native compiler does not currently support `println`, `print`, `readln`, or
`read`. A native program communicates through its exit code and through any
future standard-library interface. The entry-point return value is documented in
[program structure](../LanguageReference/program-structure.md).

## Related pages

- [Strings](../Types/strings.md)
- [Program structure](../LanguageReference/program-structure.md)
- [Implementation status](../Compiler/implementation-status.md)
