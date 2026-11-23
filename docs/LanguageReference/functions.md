# Functions

Functions are declared with an explicit return type, a name, a typed parameter
list, and a brace-delimited body.

> **Status:** Implemented in the interpreter and native compiler. The native
> compiler enforces parameter and return types more strictly than the
> interpreter. See [implementation status](../Compiler/implementation-status.md).

## Declaration

```drift
i32 add(i32 a, i32 b)
{
    return a + b;
}
```

The return type comes first, followed by the function name and parameters. Each
parameter has an explicit type and a name. Parameters are comma-separated.
Functions may have zero or more parameters.

```drift
void greet()
{
    println("Hello");
}
```

## Return types

- A non-`void` function must return a value of its declared type.
- A `void` function does not return a value.
- `return;` is valid only in a `void` function.
- `return expression;` is valid only in a non-`void` function.

```drift
i32 double(i32 value)
{
    return value * 2;
}

void announce()
{
    println("ready");
    return;
}
```

The native compiler checks that a non-`void` function returns on all supported
paths. Its check is intentionally conservative: it accepts a statement list
that contains a `return`, or an `if` with `else` where every branch returns. It
does not prove that arbitrary loops terminate.

The interpreter reports a runtime error if a non-`void` function is called
without producing a value, or if a `void` function returns a value.

## Calling functions

A call uses the function name followed by parentheses and arguments:

```drift
i32 result = add(2, 3);
println("%i", result);
```

Calls can be expressions or statements:

```drift
println("starting");
greet();
```

Argument count must match the parameter list. The native compiler also checks
argument types and adapts numeric literals to the expected parameter type.
The interpreter binds arguments by name and count but does not yet perform full
parameter type checking.

> **Verification needed:** The exact set of argument conversions permitted at a
> call site follows the general conversion rules. The planned `expression as Type`
> syntax is not implemented in either frontend. The interpreter and native
> compiler currently differ in how strictly they check argument types. See
> [type conversions](type-conversions.md).

## Forward calls and recursion

Functions may be called before their declaration appears in the source. The
native compiler collects function declarations before generating code, and the
interpreter registers top-level functions before executing the program.

Recursion is supported:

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

## Overloading and nested functions

Function overloading is not part of the established language. The native
compiler rejects duplicate function names, including names that differ only by
case. Nested function declarations are not supported by the native compiler.

> **Status:** **Unspecified** for overloading in the specification;
> **Planned** for neither feature in the current implementation. Do not rely on
> either.

## Scope and lifetime

Parameters and local variables belong to the function invocation. Calls have
their own values; recursive calls do not share the caller's locals.

The native compiler allocates parameters and locals in the function's stack
frame. The interpreter creates a new environment for each call. These are
implementation strategies; the language-level lifetime rules are described in
[scope](scope.md) and [the memory model](../Memory/memory-model.md).

Functions are not first-class values. The specification does not define
function pointers, closures, or assigning a function to a variable.

## Return values and the heap

Values are returned by value in the established implementations. A function may
return a scalar, and native compilation supports scalar return types. Returning
heap-allocated values, arrays, structs, or pointers is **Unspecified** because
those features are not yet defined. See [pointers](../Memory/pointers.md) and
[heap](../Memory/heap.md).

## The entry point

A zero-parameter function named `main` is treated specially. See
[program structure and the entry point](program-structure.md) for the exact
rules and for the difference between the interpreter and native compiler.

## Related pages

- [Program structure](program-structure.md)
- [Operators](operators.md)
- [Scope](scope.md)
- [Compile time and runtime](../Compiler/compile-time-and-runtime.md)
