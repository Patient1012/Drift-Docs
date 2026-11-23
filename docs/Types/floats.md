# Floating-point types

Drift's signed floating-point types follow IEEE 754. The specification also
lists unsigned floating-point type names, but their semantics are not yet
defined.

> **Status:** Signed floating-point types are **Implemented** in the reference
> interpreter and native compiler. Unsigned floating-point types are parsed by
> the implementations but their semantics are **Unspecified**. See
> [implementation status](../Compiler/implementation-status.md).

## Signed floating-point types

| Type | Width | IEEE 754 format | Approximate decimal precision |
| --- | ---: | --- | --- |
| `f16` | 16 bits | binary16 (half precision) | About 3–4 significant decimal digits |
| `f32` | 32 bits | binary32 (single precision) | About 7 significant decimal digits |
| `f64` | 64 bits | binary64 (double precision) | About 15–17 significant decimal digits |

Precision is finite. Values such as `0.1` cannot be represented exactly in
binary floating point, and arithmetic can round. Do not compare computed
floating-point values with `==` unless the values are known to be exactly
representable.

## Unsigned floating-point types

The specification lists:

| Type | Width |
| --- | ---: |
| `uf16` | 16 bits |
| `uf32` | 32 bits |
| `uf64` | 64 bits |

> **Status:** **Unspecified**. IEEE 754 floating-point formats encode a sign
> bit; the meaning of an "unsigned floating-point" type, its range, and its
> conversions are not defined. The names are accepted by the current lexers and
> type tables, but do not assume they provide a distinct negative-value
> restriction or a different bit layout until the language specifies it.

## Declaration and literals

```drift
var f32 ratio = 0.5;
var f64 precise = 3.141592653589793;
const f16 tiny = 1.5;
```

Floating-point literals use a decimal point:

```drift
f64 value = 2.0;
f64 fraction = 0.25;
```

Exponent notation (`1e9`), numeric separators, and type suffixes are
**Unspecified** and are not recognised by the current lexer. A literal such as
`2` is an integer literal; write `2.0` when a floating-point value is intended.

The native compiler adapts numeric literals to the expected floating-point
type. The interpreter currently performs checked numeric coercion, which is a
deviation from the intended "zero implicit conversions" rule. The planned
`expression as Type` syntax is not available in either implementation; see
[type conversions](../LanguageReference/type-conversions.md).

## Supported operations

- Arithmetic: `+`, `-`, `*`, `/`, `%`.
- Unary negation: `-`.
- Comparisons: `==`, `!=`, `<`, `<=`, `>`, `>=`.
- Function arguments and return values of the declared type.

`%` on floating-point values is a remainder operation. The native compiler
lowers it to `fmod`; this is why its linker uses the platform math library.

```drift
f64 x = 5.5;
f64 y = 2.0;

if (x % y == 1.5)
{
    println("remainder is 1.5");
}
```

## Division by zero, NaN, and infinity

The language specification does not yet define these cases. Current behaviour
differs:

- The interpreter reports a runtime error for division or remainder by zero.
- The native compiler follows IEEE 754 for floating-point division: division by
  zero produces infinity or NaN rather than a trap.
- NaN comparisons follow IEEE semantics in both implementations. `NaN != NaN`
  is true.

These are implementation behaviours, not established language guarantees. See
[compile time and runtime](../Compiler/compile-time-and-runtime.md).

> **Verification needed:** The specification should define division by zero,
> NaN comparison, infinity, rounding mode, and the behaviour of `%` for negative
> operands. Until then, guard divisors explicitly.

## f16 support

`f16` is an IEEE 754 binary16 type. Native support depends on the target's
floating-point capabilities and may be emulated. The interpreter represents
`f16` using its host language's half-precision support. Do not assume that
`f16` arithmetic is as fast or as widely supported as `f32` and `f64`.

## Related pages

- [Integers](integers.md)
- [Operators](../LanguageReference/operators.md)
- [Type conversions](../LanguageReference/type-conversions.md)
- [Compile time and runtime](../Compiler/compile-time-and-runtime.md)
