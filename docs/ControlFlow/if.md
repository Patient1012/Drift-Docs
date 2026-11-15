# `if` statements

An `if` statement executes a block when a boolean condition is true.

> **Status:** **Implemented** in the reference interpreter and native compiler.

## Syntax

```text
if (condition)
{
    statements
}
```

The condition must be enclosed in parentheses, and the body must be a
brace-delimited block. A single statement without braces is not accepted.

```drift
if (score >= 50)
{
    println("pass");
}
```

## Conditions must be boolean

The reference implementations require a `bool` condition. An integer is not
implicitly truthy:

```drift
i32 count = 1;

// if (count) { ... }        // Error: condition must be bool
if (count != 0)
{
    println("nonzero");
}
```

Comparison operators produce `bool`:

```drift
if (a == b)
{
    println("equal");
}

if (x < limit)
{
    println("below limit");
}
```

## Execution

If the condition is `true`, the block executes. If it is `false`, execution
continues after the block. An `if` does not have to have an `else`.

```drift
if (ready)
{
    println("ready");
}

println("continuing");
```

## Branching with `elif` and `else`

Use [`elif`](elif.md) for additional conditions and [`else`](else.md) for the
fallback branch. Drift uses the keyword `elif`, not `else if`.

```drift
if (score >= 90)
{
    println("excellent");
}
elif (score >= 70)
{
    println("good");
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

Only the first matching branch in the chain executes.

## Nested conditionals

Conditionals can be nested:

```drift
if (loggedIn)
{
    if (isAdmin)
    {
        println("admin");
    }
    else
    {
        println("user");
    }
}
```

Because `&&` and `||` are not established, combine conditions with nested `if`
statements or by storing intermediate `bool` values:

```drift
bool hasPermission = isAdmin;
bool accountActive = true;

if (hasPermission)
{
    if (accountActive)
    {
        println("access granted");
    }
}
```

> **Status:** Logical `&&` and `||` are **Unspecified** and are not parsed by
> the current frontends. See [operators](../LanguageReference/operators.md).

## Scope

Each branch has its own block scope. A variable declared inside an `if` body is
not visible after the block. See [scope](../LanguageReference/scope.md).

## Related pages

- [`elif`](elif.md)
- [`else`](else.md)
- [`switch`](switch.md)
- [Operators](../LanguageReference/operators.md)
- [Scope](../LanguageReference/scope.md)
