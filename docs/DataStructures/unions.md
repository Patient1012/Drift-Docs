# Unions

Unions are **not** defined by the Drift specification and are not implemented by
either reference implementation.

> **Status:** **Unspecified**. There is no established union syntax, semantics,
> or memory layout.

## What is missing

A union feature would need decisions about:

- Declaration syntax and whether it resembles structs.
- Whether fields share storage.
- How the active field is tracked, if at all.
- Alignment and size rules.
- Whether reads of an inactive field are defined.
- Whether unions are type-safe or require a separate tag.
- Whether unions can contain non-scalar fields.
- How unions are passed, returned, copied, and compared.
- How unions interact with the heap and nullable types.

None of these decisions is documented.

## Do not assume C unions

Drift uses C-style syntax, but that does not make C union rules part of Drift.
Do not write or document the following as Drift:

```c
/* C syntax, not established Drift. */
union Value {
    i32 integer;
    f64 real;
};
```

No `union` keyword is reserved by the current lexer, so this is not recognised
as a Drift declaration.

## Related pages

- [Structs](structs.md)
- [Enums](enums.md)
- [Memory model](../Memory/memory-model.md)
- [Documentation status](../status.md)
