# Structs

Structs are a planned compound type that groups named fields. The specification
contains a syntax sketch but no implementation.

> **Status:** **Planned** / **Unspecified**. `struct` is not a keyword in the
> current lexer, and neither reference implementation supports structs.

## Proposed declaration syntax

The version 0.1 specification uses a colon before the field block:

```drift
struct Player : {
    ui16 age;
    str name;
    i32 health;
}
```

> **Verification needed:** The specification example uses both `player` and
> `Player` in the same snippet, and assigns the string `"32"` to a `ui16` field.
> Those are documentation errors. The example above is a corrected *design
> sketch*, not verified syntax. The placement of the colon and the trailing
> semicolon (if any) are not established.

## Fields

A struct field has an explicit type and a name, followed by a semicolon. Field
access uses dot notation:

```text
player.name
player.age
player.health
```

The design note uses dot access for both reading and writing:

```text
player.name = "Bob";
player.age = 32;
```

This is illustrative. Field assignment rules, mutability, and const fields are
not defined.

## Functions and structs

The specification sketch shows a struct parameter:

```text
void main(struct Player player)
{
    player.name = "bob";
    player.age = 32;
}
```

A zero-parameter entry point cannot take a struct parameter, so this example
cannot be a valid automatic entry point as written. A struct-taking helper
function is more plausible, but the parameter-passing semantics are still
unverified.

## Initialization

The specification says structs can be initialized using the `:` assignment
syntax, but does not show a complete, valid instantiation. The following
questions are unresolved:

- What is the exact literal or initializer syntax?
- Are all fields required?
- Are omitted fields zero-initialized?
- Can fields have default values?
- Are structs allocated on the stack or the heap?
- Are structs copied by value or by reference?
- Can structs contain arrays, other structs, or nullable fields?
- What are the layout, alignment, and padding rules?
- Can structs be compared with `==`?
- Can structs be returned from functions?
- Are methods or associated functions part of the design?

Do not assume C struct initialization or layout.

## Implementation status

- No `struct` token exists in the shared lexer.
- No struct AST node or runtime value exists.
- The native compiler has no struct support.
- There is no runnable struct example.

## Related pages

- [Unions](unions.md)
- [Enums](enums.md)
- [Memory model](../Memory/memory-model.md)
- [Implementation status](../Compiler/implementation-status.md)
