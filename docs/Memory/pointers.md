# Pointers

Drift supports explicit pointer types with the `*` type suffix, address-of
with `&`, and dereference with `*`. Pointers are implemented in the native
compiler.

> **Status:** **Implemented** in the native compiler for pointer declarations,
> address-of (`&`), dereference (`*`), and dereference assignment (`*ptr = val`).
> Pointer arithmetic, null pointers, pointer comparison, and function pointers
> are not supported.

## Pointer type declaration

A pointer type is written with `*` after the base type:

```drift
i32* ptr;
f32* rate_ptr;
```

The `*` indicates pointer depth 1. Multiple `*` are not supported (no
pointer-to-pointer).

## Address-of operator

The `&` operator takes the address of a variable:

```drift
i32 x = 42;
i32* ptr = &x;
```

The address-of operand must be a named variable. You cannot take the address of
a literal, a temporary expression, or a struct field. The address of a local
variable must not be returned from the function (the compiler's ownership
analysis rejects dangling local address returns).

## Dereference operator

The `*` operator dereferences a pointer to read or write the value it points
to:

```drift
i32 x = 42;
i32* ptr = &x;

i32 y = *ptr;   /* read: y == 42 */
*ptr = 100;     /* write: x is now 100 */
```

Dereferencing an uninitialized or invalid pointer is undefined behaviour.

## Dereference assignment

Writing through a pointer uses `*` on the left side of an assignment:

```drift
*ptr = 200;
```

## Heap-owned values (`!`) are pointers internally

The heap-owned suffix `!` (see [heap](heap.md)) is represented internally as a
pointer with `pointer_depth = 1`. A heap-owned variable owns its allocation and
must be freed with `free()` or transferred with `move()`.

```drift
i32! p = 42;    /* heap-owned scalar, internally a pointer */
free(p);        /* deallocates the heap block */
```

## What is not supported

The following pointer features are **not** implemented:

- Pointer arithmetic (`ptr + 1`, `ptr - ptr2`).
- Null pointers or pointer comparison with `NULL`.
- Pointer-to-pointer (`i32**`).
- Function pointers.
- Taking the address of a struct field or expression.
- Returning a pointer to a local variable (rejected by ownership analysis).
- Using pointers in the interpreter.

## Relationship to `?`

The nullable-type proposal uses `?`:

```drift
i32? value = null;
```

A nullable value is not automatically a pointer. The representation of nullable
values is **Unspecified**. See [nullable types](../Types/nullable.md).

## Related pages

- [Memory model](memory-model.md)
- [Heap allocation and `!`](heap.md)
- [Nullable types](../Types/nullable.md)
- [Type conversions](../LanguageReference/type-conversions.md)
