# Memory model

Drift's language-level memory model is only partially specified. The reference
implementations have concrete storage strategies, but those strategies are not a
replacement for a language specification.

> **Status:** Local stack storage and function frames are **Implemented** in the
> native compiler and interpreter. Heap allocation, allocation lifetime,
> pointer semantics, and deallocation are **Unspecified**. See
> [implementation status](../Compiler/implementation-status.md).

## Two levels to keep separate

1. **Language semantics** — what a program is guaranteed to observe.
2. **Implementation strategy** — how a particular compiler or interpreter
   stores values.

The reference native compiler uses stack allocation for parameters and local
scalars. The reference interpreter uses host-language objects and environment
frames. Neither fact alone defines Drift's memory model.

## Stack storage and stack frames

In the native compiler, each function call has a stack frame. Parameters and
local variables are allocated in that frame. The interpreter models the same
idea with environments: a function call gets a new environment, and block
scopes chain to their parent.

```drift
i32 add(i32 a, i32 b)
{
    i32 result = a + b;
    return result;
}
```

The parameters `a` and `b` and the local `result` are private to each call.
Recursive calls get independent values.

```drift
i32 factorial(i32 n)
{
    if (n <= 1)
    {
        return 1;
    }

    return n * factorial(n - 1);
}
```

When `factorial` calls itself, the inner call does not overwrite the outer
call's `n`.

## Value returns

Scalar values are returned by value in the reference implementations. Returning
an integer or floating-point value copies the value into the caller's result.

Returning or retaining references to stack storage is not a defined language
feature. Drift does not currently have a documented mechanism for returning a
pointer to a local variable, and doing so would be invalid in most stack-based
implementations.

## Heap allocation

The design notes use a postfix `!` to request heap allocation:

```text
i32! value = 10;
i32![20] arrayName;
i32 numbers[!] = {5, 10, 20};
```

This is **not** verified syntax. The intended idea is that `!` marks a value or
array as heap-allocated instead of stack-allocated. The design notes also claim
that fixed arrays are normally stack-allocated while dynamic arrays are
heap-allocated.

See [heap](heap.md) for a detailed discussion of every documented form and the
questions that remain.

## Pointers

Drift has no established pointer type or pointer operators. The `!` marker is
described as heap allocation, not as a confirmed pointer. Do not assume that
`i32!` is the same as `i32*`. See [pointers](pointers.md).

## Structs and compound values

The allocation and layout of structs, unions, arrays, and matrices are
**Unspecified**. The documentation does not claim that they live on the stack,
the heap, or both. See [structs](../DataStructures/structs.md) and
[fixed arrays](../DataStructures/fixed-arrays.md).

## Lifetime and deallocation

The following questions are unresolved:

- How long does a stack value live? Presumably until its lexical scope or
  function frame ends, but this is not formally stated.
- How long does a heap value live?
- Is `!` an owning allocation?
- Is deallocation automatic, manual, reference-counted, or garbage-collected?
- Is there a `free`, `delete`, or `destroy` operation?
- Can a heap value outlive the function that created it?
- What happens if a heap value is copied or returned?
- Can a heap allocation fail, and how is failure reported?
- Are there destructors or cleanup hooks?

None of these has an established answer. Do not assume C `malloc`/`free`,
C++ ownership, or a garbage collector.

## Table of documented constructs

| Construct | Allocation according to design notes | Status |
| --- | --- | --- |
| Local scalar | Stack / implementation frame | Implemented (implementation strategy) |
| Function parameter | Stack / implementation frame | Implemented (implementation strategy) |
| Scalar with `!` | Heap | Unspecified |
| Fixed array (no `!`) | Stack | Planned / Unspecified |
| Fixed array with `!` | Heap | Planned / Unspecified |
| Dynamic array with `[!]` | Heap | Planned / Unspecified |
| Struct | Not stated | Unspecified |
| Union | Not stated | Unspecified |
| Pointer | No syntax established | Unspecified |
| Nullable value with `?` | Not stated | Unspecified |

## Related pages

- [Heap allocation and `!`](heap.md)
- [Pointers](pointers.md)
- [Nullable types](../Types/nullable.md)
- [Fixed arrays](../DataStructures/fixed-arrays.md)
- [Dynamic arrays](../DataStructures/dynamic-arrays.md)
- [Scope](../LanguageReference/scope.md)
