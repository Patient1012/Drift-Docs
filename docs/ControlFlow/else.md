# `else` branches

`else` provides the fallback branch of an `if`/`elif` chain.

> **Status:** **Implemented** in the reference interpreter and native compiler.

## Syntax

```drift
if (condition)
{
    // branch taken when condition is true
}
else
{
    // branch taken otherwise
}
```

The `else` keyword is followed by a brace-delimited block. Parentheses are not
used after `else`.

```drift
if (ready)
{
    println("ready");
}
else
{
    println("not ready");
}
```

The block is required. A bare statement after `else` is not accepted:

```drift
// Incorrect: the branch must be a block.
if (ready)
    println("ready");
else
    println("not ready");
```

## In a chain

`else` may follow one or more [`elif`](elif.md) branches:

```drift
if (score >= 90)
{
    println("excellent");
}
elif (score >= 50)
{
    println("pass");
}
else
{
    println("retry");
}
```

The `else` branch runs only when every preceding condition is false.

## Optional

An `if` does not require an `else`:

```drift
if (debug)
{
    println("debug mode");
}
```

If `debug` is false, execution simply continues after the `if` statement.

## Scope

The `else` block has its own scope. Variables declared inside it are not visible
after the block. See [scope](../LanguageReference/scope.md).

## Related pages

- [`if`](if.md)
- [`elif`](elif.md)
- [Scope](../LanguageReference/scope.md)
