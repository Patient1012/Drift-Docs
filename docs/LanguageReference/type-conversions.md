# Type conversions

Drift is designed to be strongly and explicitly typed. The specification states
that implicit type conversions are not performed and that explicit conversion
syntax is planned for a future version.

> **Status:** The intended rule is **Implemented** in the native compiler for
> the supported subset, but the interpreter currently performs some numeric
> coercion. Explicit casts are **Planned**. See
> [implementation status](../Compiler/implementation-status.md).

## The language rule: no implicit conversions

A value must have the type expected by its context. The specification gives this
example:

```drift
i32 x = 5;
f32 y = x; // Error: implicit conversion is not performed
```

Under the intended rule, an `i32` value cannot silently become an `f32`, and an
`f64` value cannot silently become an `i32`. This avoids hidden precision loss
and keeps overload resolution and code generation predictable.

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
different types still require an explicit conversion once that syntax exists.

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

## Explicit conversions

The specification says explicit conversion syntax is planned but does not define
the syntax or rules. The following are **Unspecified**:

- The cast or conversion operator (if any).
- Whether conversions are written as a prefix, function call, or type method.
- Integer narrowing and widening rules.
- Signed/unsigned conversions.
- Floating-point width conversions and rounding.
- Integer/floating-point conversions.
- Boolean, character, and string conversions.
- Behaviour when a value is out of range.
- Whether conversions can fail at runtime or must be checked statically.

Do not use C-style casts:

```c
/* This is C syntax, not established Drift syntax. */
i32 x = (i32)someFloat;
```

The example above is shown only to make the distinction clear; it is not valid
Drift documentation.

## Invalid conversions

Under the intended type system, an operation with mismatched operand types is an
error. The native compiler reports a semantic diagnostic rather than inserting a
conversion. The interpreter may accept some numeric cases because of the
runtime coercion noted above.

## Related pages

- [Integers](../Types/integers.md)
- [Floats](../Types/floats.md)
- [Operators](operators.md)
- [Compile time and runtime](../Compiler/compile-time-and-runtime.md)
