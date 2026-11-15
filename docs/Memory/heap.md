# Heap allocation and the `!` syntax

Drift's design notes use a postfix `!` to mark a value or array as
heap-allocated. The feature is not part of the version 0.1 specification and is
not implemented by either reference implementation.

> **Status:** **Unspecified** / **Planned**. The `!` syntax below is recorded as
> design intent. It is not verified Drift, and the allocation, ownership,
> lifetime, and deallocation rules are not defined.

## What `!` appears to mean

The notes describe `!` as a heap-allocation marker. A value written with `!`
would be stored on the heap rather than in the current stack frame. The notes do
not say that `!` is a pointer type.

### Documented forms

| Declaration | Design-note interpretation | Open questions |
| --- | --- | --- |
| `i32! value = 10;` | A 32-bit integer stored on the heap. | Is `value` an owning handle, a pointer, or the value itself? |
| `char! letter = 'a';` | A character stored on the heap. | Does a one-character heap allocation have a distinct representation? |
| `str! name = "bob";` | A string stored on the heap. | Is the string data heap-allocated, the string handle, or both? |
| `i32!? anotherValue = null;` | A nullable heap-allocated 32-bit integer. | How do `!` and `?` combine? Is the null check on the handle or the value? |
| `i32![20] arrayName;` | A fixed-size array of 20 `i32` values on the heap. | Is this the correct placement of `!`? |
| `i32 numbers[!] = {5, 10, 20};` | A dynamically sized array of `i32` values on the heap. | Why is `!` after the name here but before the bracket in `i32![20]`? |

The last two rows use conflicting placements. The documentation does not
silently choose one. The grammar needs a normative decision.

## `!` is not the boolean negation operator here

Drift uses `!` as a prefix boolean negation operator:

```drift
bool ready = false;

if (!ready)
{
    println("not ready");
}
```

In `i32! value`, the `!` is a type suffix. These are different syntactic
positions. Do not read `i32!` as "not an i32".

## `!` is not nullable

Nullability is proposed with `?`:

```drift
i32? value = null;
```

`i32!` and `i32?` are separate design notes. The combined `i32!?` suggests a
nullable heap value, but the interaction is not specified. Do not treat `!` as a
nullability marker or `?` as a heap marker.

## `!` is not a confirmed pointer

The notes describe the `!` value as heap-allocated. They do not define it as a
pointer, reference, handle, or owning smart pointer. There is no documented
address-of or dereference syntax. See [pointers](pointers.md).

## Allocation

The notes show initializers such as `= 10` and `= {5, 10, 20}`, but they do not
define an allocation operator or a way to allocate without initializing:

- There is no documented `new`, `alloc`, `malloc`, or `heap` keyword.
- There is no documented size-expression syntax.
- There is no documented failure mode for a failed allocation.
- It is not stated whether `i32! value;` without an initializer is allowed.
- It is not stated whether the allocated value is zero-initialized.

## Deallocation and ownership

The notes do not define deallocation. Specifically, they do not establish:

- Whether heap values are freed automatically.
- Whether there is a manual `free` or `delete` operation.
- Whether `!` implies ownership.
- Whether copying a `!` value duplicates the allocation or aliases it.
- Whether heap values can be returned from functions.
- Whether heap values can outlive their declaring scope.
- Whether there is a garbage collector, reference counting, arena, or destructor
  mechanism.
- What happens after a heap value is freed.

Do not assume C `malloc`/`free` or C++ ownership semantics. The feature is
incomplete without these decisions.

## Heap arrays

The notes give two array forms:

```text
i32![20] arrayName;          // fixed-size array on the heap
i32 numbers[!] = {5, 10, 20}; // dynamic array on the heap
```

The first is described in the heap note; the second is described in the dynamic
array note. They may represent different concepts:

- A fixed-size array explicitly placed on the heap.
- A dynamically sized array, whose size may change at runtime.

The relationship between the forms is **Unspecified**. See
[fixed arrays](../DataStructures/fixed-arrays.md) and
[dynamic arrays](../DataStructures/dynamic-arrays.md).

## What would need to be specified

A complete heap design would define:

1. The exact grammar of `!` for scalars, arrays, parameters, and return types.
2. Whether a `!` value is a pointer, handle, or inline heap value.
3. Allocation and initialization rules.
4. Ownership and aliasing rules.
5. Deallocation, or the garbage-collection strategy.
6. Lifetime of heap values relative to scopes and function calls.
7. Failure behaviour for allocation.
8. Interaction with nullable types, structs, arrays, and functions.
9. Whether `!` can appear in function parameter and return types.
10. Whether heap values can be compared, copied, or passed across functions.

Until then, treat the syntax as a design record, not as usable Drift.

## Related pages

- [Memory model](memory-model.md)
- [Pointers](pointers.md)
- [Nullable types](../Types/nullable.md)
- [Fixed-size arrays](../DataStructures/fixed-arrays.md)
- [Dynamic arrays](../DataStructures/dynamic-arrays.md)
