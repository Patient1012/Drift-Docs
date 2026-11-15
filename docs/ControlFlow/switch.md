# `switch` statements

Drift's design notes propose a compact `switch` statement that uses `->` arms
and omits the C `case` keyword. The feature is not implemented, and the
specification contains an older, conflicting C-style sketch.

> **Status:** **Planned** / **Unspecified**. The syntax and semantics are not
> verified. Do not use `switch` in runnable examples.

## Proposed syntax

The newer design note shows a selector followed by arms of the form
`value -> statement`:

```drift
i32 classify(i32 value)
{
    switch (value)
    {
        1 -> return 10;
        2, 3 -> return 20;
        4, 5, 6 -> return 30;
        else -> return 0;
    }
}
```

This example is illustrative only. It has not been accepted by a compiler or
confirmed by the specification.

## Conflict with the version 0.1 draft

The version 0.1 specification contains a different sketch:

```text
switch(x)
{
    case (10): return case;
    case (12): return 12;
    default: return 0;
}
```

That sketch is incomplete and malformed. For example, `return case` is not a
value, and the relationship between `case` labels and the proposed `->` arms is
undefined. The documentation therefore does not present either form as settled.

The following questions are unresolved:

- Is the arm separator `->` or `:`?
- Is the default arm written `else ->`, `default:`, or something else?
- Are arms statements, expressions, or blocks?
- Does execution fall through from one arm to the next, as in C?
- Is `break` required, forbidden, or irrelevant?
- Can multiple values share one arm, as in `2, 3 ->`?
- Are the selector and arm values required to have matching types?
- Does `switch` return a value, or is it always a statement?
- What happens if no arm matches and there is no default?
- Is the selector expression evaluated once?
- Are duplicate arm values an error?

> **Verification needed:** The language needs a normative switch specification
> before examples can be treated as valid Drift.

## Relationship to `if` chains

Until `switch` is specified, use an [`if`/`elif`/`else`](if.md) chain:

```drift
i32 classify(i32 value)
{
    if (value == 1)
    {
        return 10;
    }
    elif (value == 2)
    {
        return 20;
    }
    elif (value == 3)
    {
        return 20;
    }

    return 0;
}
```

This form uses only implemented control flow. It is more verbose, but it is
verifiable.

## Related pages

- [`if`](if.md)
- [`elif`](elif.md)
- [`else`](else.md)
- [Keywords](../LanguageReference/keywords.md)
- [Documentation status](../status.md)
