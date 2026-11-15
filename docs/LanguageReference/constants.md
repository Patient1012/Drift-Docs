# Constants

Constants are immutable variables. They must be initialized when declared and
cannot be reassigned.

> **Status:** Implemented in the interpreter and native compiler.

## Declaration

```drift
const i32 maxPlayers = 32;
const f64 gravity = 9.81;
const str greeting = "hello";
```

The syntax is the `const` keyword, an explicit type, a name, an equals sign, an
initializer, and a semicolon.

## Reassignment is an error

```drift
const i32 maxPlayers = 32;
maxPlayers = 64; // Error: cannot assign to a constant
```

The specification states that attempting to reassign a constant produces an
error. The native compiler checks this during semantic analysis. The interpreter
also rejects assignment to a constant at runtime.

## Constants are not necessarily compile-time constants

`const` establishes immutability. It does **not** by itself guarantee that the
initializer is evaluated at compile time or that the value is embedded in the
program. The reference interpreter evaluates the initializer at runtime. The
native compiler may constant-fold expressions when optimizing, but constant
folding is an implementation behaviour, not a language promise.

For the distinction between compile-time and runtime work, see
[compile time and runtime](../Compiler/compile-time-and-runtime.md).

## Scope

Constants follow normal block scope:

```drift
void main()
{
    const i32 limit = 10;

    if (limit > 0)
    {
        const i32 step = 2;
        println("%i", step);
    }

    // step is not visible here
}
```

## Initialization is required

A constant without an initializer has no value and is not accepted by the
current parsers:

```drift
const i32 limit; // not accepted
```

> **Verification needed:** The specification says constants are immutable after
> initialization but does not explicitly discuss uninitialized declarations.
> The reference implementations require an initializer.

## Related pages

- [Variables](variables.md)
- [Scope](scope.md)
- [Compile time and runtime](../Compiler/compile-time-and-runtime.md)
