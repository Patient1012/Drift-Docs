# `elif` branches

`elif` adds another condition to an `if` chain. Drift uses `elif`, not
`else if`.

> **Status:** **Implemented** in the reference interpreter and native compiler.

## Syntax

```drift
if (firstCondition)
{
    // first branch
}
elif (secondCondition)
{
    // second branch
}
elif (thirdCondition)
{
    // third branch
}
else
{
    // fallback branch
}
```

An `elif` must follow an `if` or another `elif`. It cannot appear on its own.
Like `if`, it requires parentheses around the condition and braces around the
body.

## Evaluation

The conditions are evaluated from top to bottom. The first one that is `true`
selects its branch; the remaining branches are skipped. If none match and an
[`else`](else.md) branch exists, the `else` branch runs.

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

With `score = 75`, the output is `good`. The later `elif` and the `else` are not
evaluated.

## Conditions must be boolean

Each `elif` condition follows the same rule as an `if` condition: it must be a
`bool`.

```drift
if (count == 0)
{
    println("empty");
}
elif (count > 0)
{
    println("positive");
}
else
{
    println("negative");
}
```

## No `else if` spelling

Write `elif`, not a nested `else if`:

```drift
// Incorrect style: Drift uses elif.
if (a)
{
}
else if (b)
{
}
```

The `else` branch expects a block. `elif` is the established chaining keyword.

## Related pages

- [`if`](if.md)
- [`else`](else.md)
- [Operators](../LanguageReference/operators.md)
- [Scope](../LanguageReference/scope.md)
