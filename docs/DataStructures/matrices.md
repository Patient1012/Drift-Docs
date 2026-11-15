# Matrices

The Drift specification has a section titled "Matrices" that says matrices work
like arrays and behave like mathematical matrices. It does not define syntax,
element types, dimensions, or operations. Matrices are not implemented.

> **Status:** **Planned** / **Unspecified**. The feature is not available in
> either reference implementation, and its relationship to multidimensional
> arrays is not defined.

## What the specification says

Only two statements are present:

- Matrices work like arrays.
- Matrices behave like matrices in mathematics.

There is no matrix literal syntax, declaration syntax, indexing rule, or list of
supported operations.

## Relationship to arrays

The specification's array section describes dimensions using comma-separated
indices:

```text
primitive_type array_name[x,y,z];
```

A matrix may be a special case of a two-dimensional array, a separate type, or a
library abstraction. That is **Unspecified**. See
[fixed-size arrays](fixed-arrays.md).

## Proposed syntax is not normative

The reference interpreter's design notes discuss a possible matrix literal such
as `[[1, 2]; [3, 4]]` and possible transpose and multiplication operations. That
material is a proposal for future work, not part of the language specification
or the compiler. It must not be presented as valid Drift.

```text
// Proposal only, not valid Drift today.
[[1, 2]; [3, 4]]
```

## Open questions

- Is a matrix a distinct type or a two-dimensional array?
- What is the element type: integer, floating point, or generic?
- Are dimensions fixed at declaration, runtime-sized, or both?
- Is storage row-major or column-major?
- What operations are built in: addition, subtraction, multiplication,
  transpose, determinant, inverse?
- Are operations language syntax, operators, or library functions?
- What happens on dimension mismatch or singular matrices?
- Are matrices allocated on the stack or the heap?
- Can matrices be passed to and returned from functions?
- How are matrices printed?

Do not assume a linear-algebra library or BLAS integration as part of Drift.

## Related pages

- [Fixed-size arrays](fixed-arrays.md)
- [Dynamic arrays](dynamic-arrays.md)
- [Lists](lists.md)
- [Implementation status](../Compiler/implementation-status.md)
