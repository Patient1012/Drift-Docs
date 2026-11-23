# Type conversions

Drift is designed to be strongly and explicitly typed. Implicit type conversions
are not performed. Explicit conversions use Rust-style spelling: a postfix `as`
expression written `expression as Type`.

> **Status:** The no-implicit-conversion rule is **Implemented** in the native
> compiler for the supported subset, but the interpreter currently performs some
> numeric coercion. The `as` syntax is **Planned**: it is the intended spelling
> of an explicit conversion, but neither reference implementation recognises it.
> The conversions that `as` will allow, and their results, are **Unspecified**.
> See [implementation status](../Compiler/implementation-status.md).

## The language rule: no implicit conversions

A value must have the type expected by its context. The specification gives this
example:

```drift
i32 x = 5;
f32 y = x; // Error: implicit conversion is not performed
```

Under the intended rule, an `i32` value cannot silently become an `f32`, and an
`f64` value cannot silently become an `i32`. This avoids hidden precision loss
and keeps overload resolution and code generation predictable. The planned `as`
syntax does not change this rule: writing an explicit conversion is different
from relying on an implicit one.

## Literal adaptation

Numeric literals do not have an inherent width until they are used in a typed
context. The native compiler may adapt an integer or floating-point literal to
the expected type:

```drift
i32 count = 5;
f64 ratio = 0.5;
ui8 small = 255;
```

Constant numeric expressions may also be re-analysed as the expected type:

```drift
i32 value = 1 + 2 * 3;
```

Literal adaptation is not a general implicit conversion. Two variables of
different types still require an explicit conversion. The planned spelling is
`expression as Type`; until it is implemented, write values of the expected type
instead.

## Interpreter behaviour

The reference interpreter's runtime currently coerces numeric values when
declaring or assigning a variable. For example, the following program runs in
the interpreter even though the specification example above calls it an error:

```drift
i32 x = 5;
f32 y = x;
void main()
{
    println("%f", y);
}
```

> **Verification needed:** This is an implementation deviation from the
> "zero implicit conversions" principle. Until the interpreter and native
> compiler agree, write portable code as if implicit conversions were forbidden.
> Do not use the interpreter's permissiveness as a language guarantee.

## Explicit conversions: `expression as Type`

The planned syntax follows Rust's `as` casts. The source expression is written
first, followed by `as` and the target type:

```drift
expression as Type
```

This is a **syntax sketch**, not a runnable example. `as` is not a keyword in
the current frontends, and neither implementation accepts this expression. See
[implementation status](../Compiler/implementation-status.md) and
[keywords](keywords.md).

Defining the spelling leaves the following **Unspecified**:

- Which source and target types can be used with `as`.
- Integer narrowing and widening rules, including signed/unsigned conversions.
- Floating-point width conversions and rounding.
- Integer/floating-point conversions.
- Boolean, character, and string conversions, including `str`/`str16`.
- Behaviour when a value is out of range, and whether errors are detected at
  compile time or runtime.
- Precedence and associativity of `as` relative to other operators, and whether
  casts can be chained.
- Whether `as` becomes a reserved word when the syntax is implemented.

Do not assume Rust's cast semantics or any conversion table from another
language. The spelling is borrowed; the behaviour is not yet defined by Drift.
The example above illustrates grammar only.

Do not use C-style casts:

```c
/* This is C syntax, not established Drift syntax. */
i32 x = (i32)someFloat;
```

The planned Drift spelling is `someFloat as i32`. Whether that conversion is
valid, and what it produces, is **Unspecified**.

## Invalid conversions

Under the intended type system, an operation with mismatched operand types is an
error. The native compiler reports a semantic diagnostic rather than inserting a
conversion. The interpreter may accept some numeric cases because of the
runtime coercion noted above. An explicit `as` expression cannot be used as a
workaround today because the syntax is not implemented.

## Related pages

- [Integers](../Types/integers.md)
- [Floats](../Types/floats.md)
- [Operators](operators.md)
- [Keywords](keywords.md)
- [Compile time and runtime](../Compiler/compile-time-and-runtime.md)
