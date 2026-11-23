# Variables

Variables have an explicit type and a name. A variable must be initialized when
it is declared in the current reference implementations.

> **Status:** Implemented for scalar variables in the interpreter and native
> compiler. See [implementation status](../Compiler/implementation-status.md).

## Declaration

Drift accepts two spellings. Both declare a mutable variable:

```drift
var i32 score = 100;
i32 lives = 3;
```

The specification shows both forms. The `var` form states mutability
explicitly; the bare type form is also mutable in the reference
implementations. There is no type inference: the type name is always written.

```drift
var i32 count = 0;
var f64 ratio = 0.5;
var bool ready = false;
var str name = "Drift";
```

> **Verification needed:** The specification does not explicitly state whether
> the bare typed form and the `var` form are both intended to be canonical.
> Both are accepted by the current frontends, so this documentation records
> both rather than declaring one obsolete.

## Initialization

Scalar declarations currently require an initializer:

```drift
i32 x = 5;        // valid
i32 y;            // not accepted by the current parsers
```

An uninitialized scalar is therefore **Unspecified** at the language level; it
is not silently given a default value by the documented implementations. Arrays
have separate declaration rules; see
[fixed arrays](../DataStructures/fixed-arrays.md).

## Assignment

Assignment changes the value of an existing mutable variable:

```drift
i32 count = 0;
count = count + 1;
count = 10;
```

Assignment is a statement, not an expression, and uses `=`. Assignment to a
`const` variable is an error; see [constants](constants.md).

The type of the assigned value must match the variable's declared type under the
language's strong typing rules. The interpreter currently performs checked
numeric coercion on assignment, which is an implementation deviation from the
"zero implicit conversions" principle. The planned `expression as Type`
conversion is not available yet; see [type conversions](type-conversions.md).

## Mutability

- Variables declared with `var` are mutable.
- Variables declared with a bare type are mutable in the reference
  implementations.
- Variables declared with `const` are immutable after initialization.
- Function parameters are mutable in the native compiler. The specification does
  not explicitly state parameter mutability, so treat that as an implementation
  detail.

## Scope

A variable exists only in the block where it is declared. See [scope](scope.md)
for block, function, and loop scope rules and for the open question of
shadowing.

```drift
if (true)
{
    i32 temporary = 5;
    println("%i", temporary);
}

// println("%i", temporary); // Error: not in scope
```

## Global variables

The native compiler rejects global variables and top-level statements. The
interpreter can execute top-level variable declarations in its global
environment. The specification's example describes `main` running after
top-level statements, but does not fully define global-variable semantics.

> **Status:** **Unspecified** as a language feature. The interpreter's support
> is an implementation difference, not a guarantee that global variables are
> part of Drift. Prefer declaring values inside functions.

## Naming conventions

The documentation uses:

- `lowerCamelCase` for variables and functions: `passMark`, `checkScore`.
- `UPPER_CASE` for enum members in proposed enum examples.
- Descriptive names rather than single letters, except for short loop counters.

These are documentation conventions, not enforced language rules.
