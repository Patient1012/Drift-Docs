# Basic syntax

This page describes the lexical and statement-level syntax shared by the Drift
specification and the reference implementations.

> **Status:** Implemented for the documented core. Items marked below are
> implementation details or unresolved syntax.

## Source files

Drift source files use the `.drf` extension. A source file contains declarations
and statements. The native compiler currently accepts only top-level function
declarations; the interpreter also executes top-level statements. See
[program structure](program-structure.md).

## Statements and blocks

- Statements end with a semicolon (`;`).
- A block is a sequence of statements enclosed in braces (`{` and `}`).
- Functions, `if` branches, `elif` branches, `else` branches, loops, and switch
  arms use braces. Braces are not optional.

```drift
i32 x = 5;

if (x > 0)
{
    println("positive");
}
```

## Whitespace and line endings

Whitespace separates tokens. Newlines are not significant except inside
comments and string or character literals. The language has no semicolon
insertion rule; semicolons are explicit.

## Identifiers

An identifier begins with a letter or an underscore. The remaining characters
may be letters, digits, or underscores.

```text
count
_internal
player2
```

Identifiers are case-sensitive. `score` and `Score` are different names.
`main` is special only as the entry-point name and is matched
case-insensitively by the interpreter. The native compiler also recognises
case-insensitive `main`, but rejects two functions whose names differ only by
case.

> **Verification needed:** The reference lexer uses the host language's letter
> classification, so non-ASCII letters may be accepted. The specification does
> not define Unicode identifier rules. Prefer ASCII identifiers.

## Literals

The established literal forms are:

| Literal | Example | Notes |
| --- | --- | --- |
| Integer | `42`, `-7` | Decimal digits; the minus sign is a unary operator. |
| Floating point | `3.5`, `0.25` | A decimal point followed by digits. |
| String | `"hello"` | Double quotes; escapes are documented in [Strings](../Types/strings.md). |
| Character | `'A'`, `'\n'` | Single quotes; one character. |
| Boolean | `true`, `false` | The `bool` type. |

The current lexer recognises decimal integers and simple decimal fractions. It
does not recognise hexadecimal, octal, binary, exponent notation, digit
separators, or numeric suffixes. Those forms are **Unspecified** rather than
reserved.

## Declarations

A scalar declaration has an explicit type, a name, and an initializer:

```drift
var i32 count = 0;
i32 total = 10;
const i32 limit = 100;
```

Both `var` and the bare typed form are accepted by the reference
implementations. See [variables](variables.md) and [constants](constants.md).

## Assignment

Assignment uses a single equals sign and is a statement:

```drift
count = count + 1;
```

There are no compound assignment operators (`+=`, `-=`, and so on) in the
established syntax. See [operators](operators.md).

## Function calls

A function call can be used as a statement or as an expression:

```drift
println("done");
i32 sum = add(2, 3);
```

## Comments

Drift supports `//` line comments and `/* ... */` block comments:

```drift
// A line comment

/*
   A block comment
*/
```

Comments are documented in [comments](comments.md).

## Keywords and reserved words

Keywords are lowercase. See [keywords](keywords.md) for the full list,
including words that are reserved but not yet parsed.

## Unicode and source encoding

The specification states that `str` is UTF-8 and `str16` is UTF-16, but it does
not establish a source-file encoding. The reference implementations read source
text using their host string type. Treat source encoding as **Unspecified** for
now.
