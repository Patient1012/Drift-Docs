# Memory model

Drift's memory model has two parts: the language-level semantics (what a
program can rely on) and the implementation strategy (how the reference
compiler and interpreter store values). The stack and heap stories are now
partially implemented in the native compiler.

> **Status:** Stack storage, function frames, heap-owned scalars (`!`),
> explicit pointers (`*`), address-of (`&`), dereference (`*`), and compile-time
> ownership analysis are **Implemented** in the native compiler. Heap arrays,
> interpreter support for `!` and `*`, garbage collection, and automatic
> deallocation are **Unspecified** or **Planned**. See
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

Returning a pointer to a local variable is rejected by the compiler's
ownership analysis as a dangling local address return. Heap-owned values can be
returned using `move()` to transfer ownership.

## Heap allocation

The `!` suffix marks a scalar as heap-allocated and owning:

```drift
i32! p = 42;
```

A heap-owned variable owns its allocation. The compiler performs a compile-time
ownership analysis that rejects:

- **Leak**: a heap-owned variable goes out of scope without `free()` or
  `move()`.
- **Use-after-free**: reading after `free()`.
- **Double free**: calling `free()` twice on the same variable.
- **Use-after-move**: reading after `move()`.

Use `free(p)` to deallocate a heap-owned value and `move(p)` to transfer
ownership to another variable:

```drift
i32! p = 42;
i32! q = move(p);   /* p is now moved; q owns the allocation */
free(q);            /* deallocates the heap block */
```

Heap-owned values are represented internally as pointers. See
[heap](heap.md) for details and [pointers](pointers.md) for explicit pointer
syntax.

Heap arrays (`i32![20]`, `i32 numbers[!]`), heap-owned structs, and garbage
collection are not supported.

## Pointers

Drift supports explicit pointer types:

```drift
i32* ptr = &x;
i32 y = *ptr;
*ptr = 100;
```

`&` takes the address of a variable. `*` dereferences a pointer. Pointers to
local variables must not outlive the function (the compiler rejects dangling
local address returns).

Pointer arithmetic, null pointers, pointer-to-pointer, and function pointers
are not supported. See [pointers](pointers.md).

## Structs and compound values

Structs are stack-allocated with sequential field layout. Structs cannot
currently be used as function parameters, return types, or in the interpreter.
See [structs](../DataStructures/structs.md).

The allocation and layout of unions, arrays, and matrices remain
**Unspecified**.

## Lifetime and deallocation

| Construct | Lifetime | Deallocation |
| --- | --- | --- |
| Local scalar | Until end of enclosing block or function | Automatic (stack pop) |
| Function parameter | Until function returns | Automatic (stack pop) |
| Scalar with `!` | Until `free()` or `move()` | Manual via `free()` or ownership transfer via `move()` |
| Struct | Until end of enclosing block or function | Automatic (stack pop) |
| String literal | Static, for the whole process | No deallocation (read-only static storage) |
| Pointer | Same as the variable holding it | No deallocation (points to existing storage) |

Heap-owned values must be explicitly freed or moved before their scope ends.
The compiler enforces this at compile time; there is no runtime garbage
collector.

Allocation failure (running out of memory) is not defined by the language and
is not reported in a specified way.

## String literals passed to the runtime

In the native compiler, string literals are static, NUL-terminated byte
sequences in read-only data. Runtime functions such as `io.print` and
`io.println` receive them as borrowed `str` parameters: the runtime never
allocates, mutates, or frees its argument, and the caller retains ownership.
Explicit string lengths belong to a future string representation milestone.
See [strings](../Types/strings.md) and
[native compiler runtime](../Compiler/runtime.md).

## Table of documented constructs

| Construct | Allocation | Status |
| --- | --- | --- |
| Local scalar | Stack / implementation frame | Implemented |
| Function parameter | Stack / implementation frame | Implemented |
| Scalar with `!` | Heap | Implemented (native compiler) |
| Fixed array (no `!`) | Stack | Planned |
| Fixed array with `!` | Heap | Planned |
| Dynamic array with `[!]` | Heap | Planned |
| Struct | Stack | Implemented (native compiler) |
| String literal | Static read-only data | Implemented (native compiler) |
| Union | Not stated | Unspecified |
| Pointer | Points to existing storage | Implemented (native compiler) |
| Nullable value with `?` | Not stated | Unspecified |

## Related pages

- [Heap allocation and `!`](heap.md)
- [Pointers](pointers.md)
- [Nullable types](../Types/nullable.md)
- [Fixed arrays](../DataStructures/fixed-arrays.md)
- [Dynamic arrays](../DataStructures/dynamic-arrays.md)
- [Scope](../LanguageReference/scope.md)