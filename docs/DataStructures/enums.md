# Enums

Enums are listed as a future feature in the Drift specification. A C-style enum
is documented in the project's design notes, but the feature is not specified or
implemented.

> **Status:** **Planned** / **Unspecified**. No `enum` keyword exists in the
> current lexer, and neither reference implementation supports enums.

## Proposed syntax

The design note proposes a C-style declaration:

```drift
enum levels {
    LOW,
    MIDDLE,
    HIGH
};
```

This is illustrative only. The note originally said enums work "exactly the
same as they do in C," but that claim is not supported by a specification or an
implementation. Drift's enum rules have not been established.

## Open questions

- Are members separated by commas and terminated with a semicolon after `}`?
- What is the underlying integer type?
- Are members zero-based by default?
- Can members have explicit values?
- Can two members share a value?
- Are member names scoped to the enum or visible globally?
- Can an enum value be converted to or from an integer?
- Can enums be used in `switch` arms?
- Are enums type-safe, or are they aliases for integers?
- Can enums be used as array indices or hash-map keys?
- How are enums printed with `%v` or `println`?

None of these is documented.

## Implementation status

- The shared lexer has no `enum` token.
- There is no enum AST node or runtime value.
- The native compiler has no enum support.
- There is no runnable enum example.

## Related pages

- [Structs](structs.md)
- [Unions](unions.md)
- [Switch statements](../ControlFlow/switch.md)
- [Implementation status](../Compiler/implementation-status.md)
