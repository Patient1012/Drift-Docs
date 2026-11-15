# Nullable types

Drift's design notes describe a nullable type suffix, `?`, and a `null` value.
This feature is **not** part of the version 0.1 specification and is not
implemented by the reference interpreter or native compiler.

> **Status:** **Unspecified** / **Planned**. The syntax and semantics below are
> recorded as a design proposal, not as verified language behaviour. Do not rely
> on them in runnable programs.

## Proposed syntax

Under the proposal, an ordinary type is non-nullable and adding `?` makes it
nullable:

```drift
i32? nameval = null;

if (nameval == null)
{
    println("no value");
}
else
{
    println("has a value");
}
```

The documented examples use `null` as the absent value and compare a nullable
value with `null` using `==`. The heap design notes also show a nullable
heap-allocated type:

```drift
i32!? anotherValue = null;
```

Here `!` is the proposed heap marker and `?` is the proposed nullable marker.
The combination `!?` suggests a nullable heap-allocated value, but the
interaction between these two features is **Unspecified**.

## What the design notes claim

The original design note says:

- Ordinary primitive types are non-nullable by default.
- The `?` suffix adds nullability.
- `null` represents absence.
- Nullability can be checked with an `if` statement and `== null`.

These claims are design intent. They are not backed by the specification or an
implementation.

## Conflicts and open questions

The feature needs a formal definition. The following questions are unresolved:

1. Is `null` a keyword, a literal, or a special value? It is not recognised by
   the current lexer.
2. Can `?` be applied to every type, including arrays, structs, strings, and
   function return types?
3. What is the memory representation of a nullable value? Is it a pointer, a
   tagged union, or a separate flag?
4. Does comparison with `null` perform a null check, an identity check, or a
   value check?
5. Is flow-sensitive narrowing performed after an `if (value != null)` check?
6. Can a non-nullable value be assigned `null`? It should presumably be an
   error, but the rule is not stated.
7. What happens when a nullable value is used as a non-nullable value without a
   check?
8. Are nullable values copyable and comparable with `==` when they contain
   values?
9. How does `?` interact with pointer types, references, heap allocation, and
   ownership?
10. Is there an optional-chaining or fallback operator (`?.`, `??`)? None is
    defined.
11. Is `null` allowed in `println`, and what does `%v` print for it?
12. Are nullable types implemented in the compiler, or only planned?

Until these questions are answered, nullable types should be treated as
unavailable. Do not write examples that depend on null narrowing, optional
chaining, or automatic default values.

## Relationship to pointers and the heap

The `?` suffix is not a pointer operator. The design notes do not say that a
nullable value is a pointer, and the `!` heap marker is not confirmed to be a
pointer either. See [pointers](../Memory/pointers.md) and
[heap](../Memory/heap.md).

## Related pages

- [Memory model](../Memory/memory-model.md)
- [Heap syntax](../Memory/heap.md)
- [Other value types](other-values.md)
- [Documentation status](../status.md)
