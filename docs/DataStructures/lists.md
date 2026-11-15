# Lists

Drift does not currently define a list type. There is no list syntax, list
literal, or list operation in the specification or either reference
implementation.

> **Status:** **Unspecified**. It is not established whether lists are a
> language feature or a future library feature.

## What is known

- The specification does not mention lists.
- The shared lexer has no `list` keyword.
- Neither the interpreter nor the native compiler has a list value.
- The documented collection features are [fixed arrays](fixed-arrays.md),
  [dynamic arrays](dynamic-arrays.md) (proposed), [hash maps](hash-maps.md)
  (proposed), and [matrices](matrices.md) (proposed).
- There is no standard library yet, so a library-provided list cannot be
  documented either.

## Do not invent a list type

The following are not established Drift syntax and must not be presented as such:

```text
list<i32> numbers;
i32[] numbers;
numbers.push(5);
numbers[0];
```

The examples above are deliberately generic sketches of common list APIs, not
Drift features. They are shown only to make clear what the language does *not*
currently define.

## Questions that must be answered

If lists are added, the design will need to decide:

- Whether lists are built-in or library types.
- Whether they are generic and, if so, what generic syntax Drift uses.
- Whether they grow dynamically and how capacity is managed.
- Whether they are value types or reference types.
- How elements are accessed, appended, inserted, removed, and iterated.
- Whether indices are bounds-checked.
- How memory is allocated and freed.
- How lists interact with nullable types and heap allocation.
- Whether lists can be passed to or returned from functions.

Until then, use a fixed-size array only if the array syntax is accepted by the
implementation you are using; otherwise represent small collections with
individual variables or a hash map once that feature exists.

## Related pages

- [Fixed-size arrays](fixed-arrays.md)
- [Dynamic arrays](dynamic-arrays.md)
- [Hash maps](hash-maps.md)
- [Documentation status](../status.md)
