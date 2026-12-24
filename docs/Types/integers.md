# Integers

Drift provides signed and unsigned integer types at four widths.

> **Status:** **Implemented** in the reference interpreter and native compiler.
> Overflow and out-of-range rules are not specified; see below.

## Signed integer types

| Type | Width | Range |
| --- | ---: | --- |
| `i8` | 8 bits | -128 to 127 |
| `i16` | 16 bits | -32,768 to 32,767 |
| `i32` | 32 bits | -2,147,483,648 to 2,147,483,647 |
| `i64` | 64 bits | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |

## Unsigned integer types

| Type | Width | Range | Status |
| --- | ---: | --- | --- |
| `ui8` | 8 bits | 0 to 255 | Implemented |
| `ui16` | 16 bits | 0 to 65,535 | Implemented |
| `ui32` | 32 bits | 0 to 4,294,967,295 | Implemented |
| `ui64` | 64 bits | 0 to 18,446,744,073,709,551,615 | Not in lexer; not implemented |

The unsigned prefix is `ui`, not `u`. `ui32` is a type; `u32` is not. `ui64` is
not recognised by the current lexer and is not implemented.

## Signed 64-bit integer

| Type | Width | Range | Status |
| --- | ---: | --- | --- |
| `i64` | 64 bits | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | Lexed but not implemented |

`i64` is recognised by the lexer but the parser rejects it with "type 'i64' is
not supported yet". Do not use `i64` in current code.

## Declaration

```drift
var i32 count = 0;
var ui8 small = 255;
var i64 large = 10000000000;
const i32 answer = 42;
```

The type is always written explicitly. There is no integer type inference and
no suffix on integer literals in the established syntax.

## Literals

Integer literals use decimal digits:

```drift
i32 positive = 42;
i32 negative = -7;
```

The minus sign is a unary operator, not part of the literal token. Hexadecimal,
octal, binary, exponent, and digit-separator forms are **Unspecified** and are
not recognised by the current lexer.

Numeric literals adapt to the expected type in a typed context in the native
compiler:

```drift
ui8 byte = 200;
i64 big = 1000000;
```

## Arithmetic

The arithmetic operators are `+`, `-`, `*`, `/`, and `%`:

```drift
i32 sum = 10 + 5;
i32 difference = 10 - 5;
i32 product = 10 * 5;
i32 quotient = 10 / 5;
i32 remainder = 10 % 3;
```

Operands must have the same Drift type under the intended type rules. Integer
division truncates toward zero in the reference implementations. See
[operators](../LanguageReference/operators.md) for precedence.

## Overflow and out-of-range values

Integer overflow is **Unspecified** by the language specification. The reference
implementations currently differ:

- The native compiler emits ordinary LLVM integer operations. Signed overflow
  wraps according to the target's LLVM behaviour; it does not insert runtime
  overflow checks.
- The interpreter uses checked numeric conversion and can report an
  out-of-range value when coercing to a declared type.

Do not rely on either behaviour as a language guarantee. See
[compile time and runtime](../Compiler/compile-time-and-runtime.md).

> **Verification needed:** The specification defines widths but does not define
> overflow, out-of-range assignment, signed/unsigned mixing, or the exact
> conversion rules between widths. These behaviours must be specified before
> portable programs can depend on them.

## Signed and unsigned mixing

There are no general implicit conversions. Mixing a signed and an unsigned
integer in an arithmetic or comparison expression is therefore not established.
Use values of the same type, and avoid assuming that a negative signed value
becomes a large unsigned value. The planned explicit-conversion syntax is
`expression as Type` (see
[type conversions](../LanguageReference/type-conversions.md)), but it is not
implemented and its conversion rules are **Unspecified**.

## Related pages

- [Floats](floats.md)
- [Operators](../LanguageReference/operators.md)
- [Type conversions](../LanguageReference/type-conversions.md)
- [Compile time and runtime](../Compiler/compile-time-and-runtime.md)
