# Dynamic arrays

Dynamic arrays are a proposed array form whose size is determined at runtime
rather than fixed at compile time. The design note is incomplete and uses a
different `!` placement from the heap-array note.

> **Status:** **Unspecified** / **Planned**. Dynamic arrays are not part of the
> version 0.1 specification and are not implemented by either reference
> implementation.

## Proposed syntax

The current design note shows:

```text
i32 ages[!] = {5, 10, 20};

str names[!];
```

This is a syntax proposal, not verified Drift. It suggests:

- `[!]` marks an array as dynamically sized.
- The element type is written before the name: `i32` or `str`.
- An initializer may follow with brace-style values.
- An array may be declared without an initializer, as in `str names[!];`.

> **Verification needed:** The spec does not define `[!]`, brace initializers,
> or the placement of `!`. The heap note instead shows `i32![20] arrayName;` for
> a heap-allocated fixed array. The two forms are not interchangeable until the
> grammar is specified.

## Intended behaviour

The design note claims:

- Dynamic arrays are accessed and indexed like normal arrays.
- They are allocated on the heap at runtime.
- They have a performance cost compared with fixed arrays, which the note says
  are normally allocated on the stack.

The note does **not** define:

- Whether the size can grow or shrink after creation.
- How to append, insert, remove, or clear elements.
- How to obtain the current length or capacity.
- What happens when the array is full.
- Whether a dynamic array owns its heap allocation.
- When and how the allocation is freed.
- Whether indexes are bounds-checked.
- Whether an empty declaration such as `str names[!];` has zero elements or an
  unspecified capacity.
- Whether arrays are copied by value or by reference.
- Whether dynamic arrays can be passed to or returned from functions.
- How dynamic arrays interact with nullable (`?`) or heap (`!`) types.

Do not assume a standard-library `push`, `pop`, `length`, or iterator API. None
is documented.

## Example status

The following is illustrative only and is not a runnable Drift program:

```text
i32 numbers[!] = {5, 10, 20};
i32 first = numbers[0];
```

The indexing syntax is shown in the design notes, but the array grammar itself
is unresolved.

## Implementation status

- The interpreter has fixed two-dimensional array nodes and runtime storage, but
  dynamic arrays are not implemented.
- The native compiler rejects arrays and array access.
- No lexer token, parser rule, or runtime type currently implements `[!]`.

## Related pages

- [Fixed-size arrays](fixed-arrays.md)
- [Matrices](matrices.md)
- [Heap](../Memory/heap.md)
- [Memory model](../Memory/memory-model.md)
- [Documentation status](../status.md)
