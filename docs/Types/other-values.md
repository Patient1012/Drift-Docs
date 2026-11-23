# Other value types: bool, char, and void

This page covers the remaining primitive types. Strings are documented in
[Strings](strings.md), and nullable types in [Nullable types](nullable.md).

> **Status:** `bool`, `char`, and `void` are **Implemented** in the reference
> interpreter and native compiler. See
> [implementation status](../Compiler/implementation-status.md).

## `bool`

`bool` represents a truth value. The literals are `true` and `false`.

```drift
var bool ready = false;
ready = true;

if (ready)
{
    println("ready");
}
```

The comparison operators produce `bool`:

```drift
bool passing = score >= 50;
bool different = a != b;
```

Unary `!` negates a `bool`:

```drift
if (!ready)
{
    println("not ready");
}
```

Conditions in `if`, `elif`, and `while` must be `bool` in the reference
implementations. An integer is not automatically truthy:

```drift
i32 count = 1;

// if (count) { ... }        // Error: condition must be bool
if (count != 0)
{
    println("nonzero");
}
```

The specification does not define implicit conversions between integers and
booleans. Do not assume C-style truthiness. The planned `as` syntax does not
define integer/boolean conversions either; see
[type conversions](../LanguageReference/type-conversions.md).

## `char`

`char` represents a character. Character literals use single quotes:

```drift
var char letter = 'A';
var char newline = '\n';
char digit = '7';
```

The specification describes `char` as a Unicode character. The native compiler
represents it as a 32-bit value. The interpreter's representation is based on
its host runtime.

> **Verification needed:** The specification does not define the character
> encoding, whether a `char` is a Unicode scalar value or a UTF-16 code unit,
> how characters are indexed in strings, or how character comparisons and
> conversions work. Prefer ASCII characters in examples until this is resolved.

Character escapes use the same escape sequences as strings. See
[Strings](strings.md#escape-sequences).

## `void`

`void` is a function return type. It means the function does not produce a
value.

```drift
void greet()
{
    println("Hello");
}
```

`void` is not a value type. The specification and reference implementations do
not establish variables of type `void`, and `void` cannot be used as a function
parameter type in the native compiler's supported subset.

A `void` function may use `return;` to exit early, but must not return a value:

```drift
void check(bool ready)
{
    if (!ready)
    {
        return;
    }

    println("ready");
}
```

## `null`

`null` is not a value of `bool`, `char`, or `void`. Nullability is a proposed
type feature and is not implemented. See [Nullable types](nullable.md).

## Related pages

- [Integers](integers.md)
- [Floats](floats.md)
- [Strings](strings.md)
- [Nullable types](nullable.md)
- [Operators](../LanguageReference/operators.md)
