# Pointers

Drift does not currently define pointer types or pointer operators.

> **Status:** **Unspecified**. There is no pointer syntax in the specification,
> no pointer token in the lexer, and no pointer support in either reference
> implementation.

## What is missing

The following C concepts have no established Drift equivalent:

- A pointer type declaration.
- The address-of operator (`&`).
- Dereferencing (`*`).
- Null pointers.
- Pointer arithmetic.
- Pointer comparison.
- Function pointers.
- References or borrows.

Do not write C-style pointer declarations and assume they are Drift:

```c
/* C syntax, not established Drift. */
i32 *pointer;
pointer = &value;
i32 copied = *pointer;
```

The `*` and `&` operators are not defined for pointers in Drift. `*` is
multiplication when used as a binary operator; `&` is not a documented operator
at all.

## Relationship to `!`

The heap design notes use `!` for heap-allocated values:

```text
i32! value = 10;
```

It is tempting to read this as a pointer, but the notes do not say that. `!` is
described as a heap-allocation marker. Whether the resulting value is a pointer,
a handle, an owning reference, or an inline heap value is **Unspecified**. See
[heap](heap.md).

## Relationship to `?`

The nullable-type proposal uses `?`:

```drift
i32? value = null;
```

A nullable value is not automatically a pointer. The representation of nullable
values is **Unspecified**. See [nullable types](../Types/nullable.md).

## Open design questions

- Does Drift intend to have pointers at all?
- If `!` is a pointer, how are addresses taken and dereferenced?
- Are pointers nullable by default?
- Is there pointer arithmetic?
- Are pointers typed and checked?
- How does pointer lifetime relate to stack frames and heap allocations?
- Is there an ownership or borrow-checking model?
- Can pointers be returned from functions?
- Can pointers point to stack values, or only heap values?
- How do pointers interact with arrays, structs, and strings?

None of these is answered by the current documentation.

## Guidance

Use scalar values and value returns until a pointer design is specified. If you
need to refer to a heap value, treat the heap feature as unavailable rather than
substituting C pointer syntax.

## Related pages

- [Memory model](memory-model.md)
- [Heap allocation and `!`](heap.md)
- [Nullable types](../Types/nullable.md)
- [Type conversions](../LanguageReference/type-conversions.md)
