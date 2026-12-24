# Operators

Drift uses C-style operator symbols. The current frontends implement arithmetic,
comparison, unary negation, and boolean negation. Logical and bitwise operators
are not established.

> **Status:** Implemented for the operators listed below. Unlisted operators
> are **Unspecified** or **Planned**; see the end of this page.

## Arithmetic operators

| Operator | Meaning | Example |
| --- | --- | --- |
| `+` | Addition | `a + b` |
| `-` | Subtraction | `a - b` |
| `*` | Multiplication | `a * b` |
| `/` | Division | `a / b` |
| `%` | Modulus / remainder | `a % b` |

Arithmetic requires operands of the same Drift type. Numeric literals may adapt
to an expected type in the native compiler. There are no general implicit
conversions. See [type conversions](type-conversions.md).

```drift
i32 sum = 10 + 5;
i32 difference = 10 - 5;
i32 product = 10 * 5;
i32 quotient = 10 / 5;
i32 remainder = 10 % 3;
```

Integer division truncates toward zero in the reference implementations.
Floating-point `%` is a remainder operation; the native compiler lowers it to
`fmod`. The specification does not define division by zero, integer overflow, or
the sign of a remainder for negative operands. Those cases are **Unspecified**;
see [compile time and runtime](../Compiler/compile-time-and-runtime.md) for the
current implementation differences.

## Unary operators

| Operator | Meaning | Example |
| --- | --- | --- |
| `-` | Numeric negation | `-value` |
| `!` | Boolean negation | `!ready` |
| `&` | Address-of | `&x` |
| `*` | Pointer dereference | `*ptr` |

`!` is implemented for `bool` values. Do not confuse it with the `!` suffix used
in the heap syntax (`i32!`); the two uses are syntactically and semantically
distinct.

`&` takes the address of a variable. `*` dereferences a pointer. Both are
implemented in the native compiler. See [pointers](../Memory/pointers.md).

Unary `+` is not established.

## Pointer dereference assignment

Writing through a pointer uses `*` on the left side of an assignment:

```drift
i32 x = 42;
i32* ptr = &x;
*ptr = 100;   /* x is now 100 */
```

This is implemented in the native compiler.

## Comparison operators

| Operator | Meaning |
| --- | --- |
| `==` | Equal |
| `!=` | Not equal |
| `<` | Less than |
| `<=` | Less than or equal |
| `>` | Greater than |
| `>=` | Greater than or equal |

Comparisons produce a `bool`.

```drift
if (score >= 50)
{
    println("pass");
}
```

Ordering comparisons (`<`, `<=`, `>`, `>=`) require numeric operands in the
native compiler. Equality requires equal types, or compatible numeric literals.
The interpreter currently performs more permissive numeric comparison.

Chained comparisons are parsed as left-associative binary expressions, not as a
mathematical chain. `a < b < c` is therefore not a valid chained comparison and
should be written with `&&`-style logic, which is not yet available; use nested
`if` statements or boolean variables instead.

## Operator precedence and associativity

The current frontends use the following precedence, from highest to lowest:

| Level | Operators | Associativity |
| --- | --- | --- |
| 1 | Unary `-`, `!` | Right |
| 2 | `*`, `/`, `%` | Left |
| 3 | `+`, `-` | Left |
| 4 | `<`, `<=`, `>`, `>=` | Left |
| 5 | `==`, `!=` | Left |

Parentheses group expressions explicitly:

```drift
i32 a = 10 + 5 * 2;     // 20
i32 b = (10 + 5) * 2;   // 30
```

> **Verification needed:** The specification lists arithmetic and comparison
> operators but does not formally specify precedence. The table above reflects
> the shared reference parser. Treat it as current implementation behaviour
> until the specification defines precedence.

## Assignment

Assignment is a statement and uses `=`:

```drift
count = count + 1;
```

There are no compound assignment operators (`+=`, `-=`, `*=`, `/=`, `%=`) in
the established syntax.

Increment and decrement operators (`++`, `--`) are not defined. The draft `for`
loop example uses `i++`, but that operator is not established elsewhere and the
`for` loop itself is not implemented. See [loops](../ControlFlow/loops.md).

## Operators that are not established

The following C-style operators are **not** part of the documented language:

- Logical `&&` and `||`.
- Bitwise `&`, `|`, `^`, `~`, `<<`, and `>>`.
- Compound assignment operators (`+=`, `-=`, `*=`, `/=`) are not part of the
  documented language, but the native compiler recognises them for scalar
  variables, with compile-time ownership checks. Treat them as an
  implementation-specific extension; see
  [implementation status](../Compiler/implementation-status.md).
- Increment and decrement (`++`, `--`).
- The conditional operator (`?:`).
- Pointer arithmetic (`ptr + 1`, `ptr - ptr2`).
- Null pointers or pointer comparison.
- Pointer-to-pointer (`i32**`).
- Function pointers.
- The planned explicit-conversion operator `as` (`expression as Type`). It is
  not in the precedence table above; see
  [type conversions](type-conversions.md).

The current lexer recognises `!` for boolean negation and `%` for remainder. It
does not tokenise `&&`, `||`, or bitwise operators. Do not assume C behaviour.
If these operators are added later, their precedence and semantics will need to
be specified.
