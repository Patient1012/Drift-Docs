# Loops

Drift currently implements the `while` loop. `for`, `do`, and `break` are
reserved words but are not parsed or implemented.

> **Status:** `while` is **Implemented**. `for` and `do` are **Planned**.
> Loop-exit and iteration semantics for the planned loops are **Unspecified**.

## `while` loops

```drift
var i32 count = 0;

while (count < 3)
{
    println("%i", count);
    count = count + 1;
}
```

The condition is enclosed in parentheses and must be a `bool`. The body is a
brace-delimited block.

```drift
while (ready)
{
    println("waiting");
    ready = false;
}
```

There is no implicit truthiness. An integer condition is an error:

```drift
i32 n = 1;

// while (n) { ... }         // Error: condition must be bool
while (n != 0)
{
    n = n - 1;
}
```

### Execution

The condition is evaluated before each iteration. If it is `true`, the body
runs. If it is `false`, the loop ends and execution continues after it. A loop
whose condition never becomes false does not terminate.

```drift
var i32 total = 0;
var i32 i = 1;

while (i <= 5)
{
    total = total + i;
    i = i + 1;
}

println("%i", total); // 15
```

### Scope

The loop body has block scope. Variables declared inside it are not visible
after the loop. Whether each iteration creates a fresh environment is an
implementation detail; do not rely on values from a previous iteration.

## `for` loops

The specification's future-features list includes `for` loops, and the draft
contains this sketch:

```text
for (i32 i =0, i =<3, i++)
{
    println(i)
}
```

This sketch is **not** a valid Drift program under the current language rules:

- The draft uses commas between the initializer, condition, and update, but no
  separator rule is established.
- `=<` is not an operator; the comparison operator is `<=`.
- `i++` is not an established increment operator.
- The statement `println(i)` lacks a semicolon.
- There is no established `for` grammar or scoping rule.

> **Status:** **Planned** and **Unspecified**. Do not present the sketch as
> working syntax. Use `while` until a `for` design is accepted.

A likely future form would separate the three clauses with semicolons, as in C,
but that is **not** established. The documentation will not invent it.

## `do` loops

`do` is reserved by the current lexer but is not parsed. No syntax or
post-condition semantics are established.

> **Status:** **Planned** / **Unspecified**.

## `break` and loop exit

`break` is reserved by the current lexer but is not parsed. There is no
established way to exit a loop early other than making the condition false.

> **Status:** **Planned** / **Unspecified**.

The `continue` keyword is not recognised at all. Its semantics are
**Unspecified**.

## Related pages

- [`if`](if.md)
- [Operators](../LanguageReference/operators.md)
- [Scope](../LanguageReference/scope.md)
- [Keywords](../LanguageReference/keywords.md)
