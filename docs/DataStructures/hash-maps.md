# Hash maps

The Drift specification proposes a built-in generic hash-map type named `hash`.
It is not implemented.

> **Status:** **Planned**. `hash`, `foreach`, and `in` are not keywords in the
> current lexer, and neither reference implementation provides hash maps.

## Canonical name

The type is called `hash` in the specification, not `map`. The documentation
uses "hash map" as the general term and `hash<...>` for the proposed type.

## Declaration

The proposed syntax is:

```drift
hash<key_type, value_type> variableName;
```

Example:

```drift
hash<str, i32> scores;
```

The first type is the key type; the second is the stored value type. Both are
explicit.

> **Verification needed:** Generic types are listed as a future feature. The
> specification does not define generic syntax in general, so `hash<...>` is a
> proposal rather than an established generic mechanism.

## Initialization

The specification proposes the `:` assignment form:

```drift
hash<str, i32> scores : {
    "Bob": 32,
    "Jim": 17
};
```

This is illustrative and has not been parsed or tested. Key/value separators,
duplicate-key handling, and empty initialization are not verified.

## Access and assignment

The proposed access syntax uses square brackets:

```drift
println("%i", scores["Bob"]);
scores["Bob"] = 50;
scores["Alice"] = 90;
```

The specification says new keys may be added by assigning a value. This differs
from arrays, whose size is fixed. It also raises questions about missing keys
and memory growth.

## Function parameters

The specification proposes passing a hash map to a function:

```drift
void printScores(hash<str, i32> scores)
{
    println("%i", scores["Bob"]);
}
```

Pass-by-value versus pass-by-reference and mutability are not defined.

## Iteration

The specification proposes `foreach` with a key/value pair:

```drift
foreach (key, value in scores)
{
    println("%s", key);
    println("%i", value);
}
```

`foreach` and `in` are not reserved and are not implemented. Iteration order is
not specified.

## Open questions

- What hashing and equality rules apply to each key type?
- Are keys copied or referenced?
- What happens when a key is missing on read?
- Are duplicate keys in an initializer an error?
- Is iteration order insertion order, hash order, or unspecified?
- Can a hash map be resized or cleared?
- What is the memory layout and allocation strategy?
- Are hash maps copied by value or by reference when passed or assigned?
- Can they be compared?
- Are they available in the native compiler, the interpreter, or neither?

## Implementation status

Neither reference implementation provides hash maps. The interpreter's runtime
has no map value, and the native compiler's supported subset contains only
scalars.

## Related pages

- [Lists](lists.md)
- [Fixed-size arrays](fixed-arrays.md)
- [Matrices](matrices.md)
- [Implementation status](../Compiler/implementation-status.md)
