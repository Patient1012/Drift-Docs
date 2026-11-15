# Scope

Scope determines where a variable or constant can be used. Drift uses lexical,
block-based scope.

> **Status:** Implemented for local variables and parameters. Global variables
> and some shadowing details are **Unspecified**. See
> [implementation status](../Compiler/implementation-status.md).

## Block scope

A declaration is visible in the block where it is declared, starting after the
declaration, and in nested blocks. It is not visible after the block ends.

```drift
void main()
{
    i32 x = 5;

    if (x > 0)
    {
        i32 y = 10;
        println("%i", x + y); // x and y are visible
    }

    // println("%i", y); // Error: y is out of scope
}
```

The specification states: "Variables exist only within the block in which they
are declared."

## Function scope

Parameters and local variables belong to the function call. A function body
does not see the local variables of its caller.

```drift
void inner()
{
    // The caller's locals are not visible here.
}

void outer()
{
    i32 local = 1;
    inner();
}
```

The native compiler creates a separate scope for a function body and child
scopes for branches and loops. The interpreter uses an environment chain with a
new environment for function calls and blocks.

## Branch and loop bodies

Each branch of an `if`/`elif`/`else` chain has its own block scope. A `while`
body also has block scope. A variable declared inside a branch or loop body is
not visible outside it.

```drift
while (condition)
{
    i32 iterationValue = 1;
    // ...
}

// iterationValue is not visible here.
```

> **Verification needed:** Whether a loop body gets a fresh environment on each
> iteration is an implementation detail, not a specified language rule. The
> interpreter currently creates a fresh child environment per iteration; the
> native compiler uses stack storage. Do not depend on stale values from a
> previous iteration.

## Shadowing

The specification does not define shadowing. The native compiler uses child
scopes and follows a "most recent declaration wins" rule when the same name is
redeclared in the same scope. The interpreter also allows environments to
shadow names.

> **Status:** **Unspecified**. Avoid shadowing in documented examples. If the
> language later defines shadowing rules, this section must be updated.

## Global scope

The specification's entry-point section mentions top-level statements, but does
not define a full global-variable model. The native compiler rejects global
variables and top-level statements. The interpreter executes top-level variable
declarations in a global environment.

> **Status:** **Unspecified** as a language feature. Treat global variables as
> unsupported for portable Drift programs. See
> [program structure](program-structure.md).

## Lifetime

Lexical scope controls name visibility; lifetime describes when storage exists.
For local scalars, the reference implementations keep storage alive for the
enclosing function invocation. Values do not become invalid merely because an
inner block ends if no reference to them exists; however, Drift does not yet
have a fully specified reference or ownership model.

Heap allocation, dynamic arrays, pointer returns, and deallocation are
**Unspecified**. See [memory model](../Memory/memory-model.md).

## Related pages

- [Variables](variables.md)
- [Constants](constants.md)
- [Functions](functions.md)
- [Memory model](../Memory/memory-model.md)
