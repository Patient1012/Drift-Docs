# Fixed-size arrays

Fixed-size arrays are a planned data structure. The design intent is that the
size is chosen when the array is declared and cannot change afterwards.

> **Status:** **Planned** / **Unspecified**. No reference implementation
> currently accepts array declarations or indexing from parsed Drift source.
> See [implementation status](../Compiler/implementation-status.md).

## Design intent

The specification says:

- Arrays are initialized with a specific size.
- The size cannot change after initialization.
- Dimensions are written in square brackets after the array name.
- A fixed array can be initialized with a `:` form.

A *syntax sketch* based on the specification looks like this:

```text
mutability_type(optional) primitive_type array_name[x,y,z];
mutability_type(optional) primitive_type array_name[x,y,z] : { ... };
```

The specification's own example is malformed:

```text
i32 prices[2,3] :{12,3},{6,3},{8,3}};
```

It has unbalanced braces and does not establish how rows, columns, or values are
separated. It is recorded here only to show the current state of the design; it
is not presented as valid Drift.

## Heap-allocated fixed arrays

The heap design note shows a different placement for the `!` marker:

```text
i32![20] arrayName;
```

This is described as allocating a fixed array of 20 `i32` values on the heap.
The relationship between `i32![20]` and the `arrayName[x,y,z]` declaration form
is unresolved. See [heap](../Memory/heap.md).

> **Verification needed:** The documentation currently shows both
> `i32![20] arrayName;` and `i32 numbers[!];` styles. They must not be assumed to
> be interchangeable. The grammar needs a single normative form.

## Access and assignment

The design notes use bracket access:

```text
arrayName[12] = 100;
```

For multiple dimensions, indexing is shown with comma-separated indices in the
reference parser's unreachable array-access code:

```text
arrayName[x, y]
```

Neither form is verified end to end. The following are unresolved:

- Whether indices are comma-separated or use repeated brackets.
- Whether indices are zero-based.
- Whether out-of-bounds access is checked, traps, or is undefined.
- Whether an array knows its length.
- Whether arrays are value types or references.
- Whether arrays can be passed to and returned from functions.
- Whether arrays can be compared or copied.

## Initialization

The specification suggests an initializer introduced by `:`, but does not define
its grammar. The following questions are open:

- Are values separated by commas?
- How are rows and columns delimited?
- Are all elements required to be initialized?
- Are missing elements zero-initialized?
- Can an array be declared without an initializer?

Do not assume C initializer syntax. Drift examples in this repository do not
present `{1, 2, 3}` as established array syntax unless they are explicitly
labelled as a proposal.

## Implementation status

- The interpreter has internal AST and runtime nodes for a fixed two-dimensional
  array, but the parser cannot currently produce them from source.
- The native compiler rejects arrays and array access.
- There is no runnable fixed-array example in the repository.

## Related pages

- [Dynamic arrays](dynamic-arrays.md)
- [Matrices](matrices.md)
- [Heap](../Memory/heap.md)
- [Memory model](../Memory/memory-model.md)
- [Implementation status](../Compiler/implementation-status.md)
