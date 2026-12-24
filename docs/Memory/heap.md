# Heap allocation and the `!` syntax

Drift supports heap-owned scalar values with a postfix `!` type suffix. A
heap-owned variable owns its allocation and must be freed with `free()` or
transferred with `move()` before its scope ends.

> **Status:** **Implemented** in the native compiler for scalar heap-owned
> variables (`i32!`, `f32!`, etc.). Heap arrays, the interpreter, and the
> combined `!?` nullable-heap form are not supported.

## Declaration

A heap-owned scalar is declared with `!` after the type name:

```drift
i32! p = 42;
f32! rate = 1.5;
char! letter = 'a';
```

The `!` suffix means the value is stored on the heap and the variable is an
owning handle to that allocation. The compiler represents a heap-owned value as
a pointer internally.

A declaration must include an initializer. There is currently no way to declare
a heap-owned variable without initializing it.

## `!` is not boolean negation

Drift also uses `!` as a prefix boolean negation operator:

```drift
bool ready = false;

if (!ready)
{
    println("not ready");
}
```

In `i32! p`, the `!` is a type suffix attached to the type name. These are
different syntactic positions and do not conflict.

## Reading and writing heap-owned values

A heap-owned variable can be read and assigned like an ordinary variable:

```drift
i32! p = 42;
println("%i", p);   /* prints 42 */
p = 100;
println("%i", p);   /* prints 100 */
```

Reading a heap-owned variable yields the value it points to. Assignment stores
a new value into the existing allocation; it does not allocate a new heap block.

## Ownership analysis

The compiler performs a compile-time ownership and lifetime analysis on
heap-owned variables. A heap-owned variable starts in the **owned** state and
must transition to **freed** or **moved** before its scope ends.

The analysis rejects:

- **Leak**: a heap-owned variable goes out of scope without being freed or
  moved.
- **Use-after-free**: a variable is read after `free()`.
- **Double free**: `free()` is called on the same variable twice.
- **Use-after-move**: a variable is read after `move()`.
- **Dangling local address return**: returning the address of a local variable.

## `free()` and `move()`

Two builtins manage heap-owned values:

| Builtin | Meaning |
| --- | --- |
| `free(x)` | Deallocates the heap block owned by `x`. After this, `x` is in the freed state and cannot be used. |
| `move(x)` | Transfers ownership of `x`'s heap block to a new variable. After this, `x` is in the moved state and cannot be used. |

```drift
i32! p = 42;
i32! q = move(p);   /* ownership transfers to q; p is now moved */
free(q);            /* q frees the heap block */
```

`move()` is typically used when returning a heap-owned value from a function or
passing ownership to another variable. `free()` is used when the heap block is
no longer needed.

## `!` is not nullable

Nullability is proposed with `?`:

```drift
i32? value = null;
```

`i32!` and `i32?` are separate features. The combined `i32!?` is not supported.
Do not treat `!` as a nullability marker or `?` as a heap marker.

## `!` is a pointer internally

The compiler represents a heap-owned value as a pointer (`pointer_depth = 1`).
The `!` suffix is therefore related to pointers, but it is not the same as an
explicit `*` pointer type. See [pointers](pointers.md) for explicit pointer
syntax.

## What is not supported

The following heap-related features are **not** implemented:

- Heap arrays (`i32![20]`, `i32 numbers[!]`).
- Heap-owned structs or arrays.
- Heap values in function parameters or return types.
- Returning a heap-owned value from a function without `move()`.
- Garbage collection, reference counting, or automatic deallocation.
- Using heap-owned values in the interpreter.
- Allocation failure handling.

## Related pages

- [Memory model](memory-model.md)
- [Pointers](pointers.md)
- [Nullable types](../Types/nullable.md)
- [Fixed-size arrays](../DataStructures/fixed-arrays.md)
- [Dynamic arrays](../DataStructures/dynamic-arrays.md)
- [Implementation status](../Compiler/implementation-status.md)
