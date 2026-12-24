# Structs

Structs are a compound type that groups named fields. A struct declaration
defines a new type; struct variables are stack-allocated with sequential field
layout; fields are read and written with dot notation.

> **Status:** **Implemented** in the native compiler. Struct declarations,
> field access, and field assignment are supported. Structs cannot currently be
> used in the interpreter, passed as function parameters, or returned from
> functions.

## Declaration syntax

A struct is declared at the top level:

```drift
struct Player {
    ui16 age;
    str name;
    i32 health;
};
```

The keyword `struct` introduces the declaration, followed by the struct name,
a brace-delimited field list, and a terminating semicolon. Each field has an
explicit type and a name, terminated by a semicolon.

Field types can be any scalar type or another previously declared struct type.
Heap-owned (`!`) and pointer (`*`) fields are not supported.

## Field access

Fields are read and written with dot notation:

```drift
struct Player {
    ui16 age;
    str name;
    i32 health;
};

void main()
{
    struct Player player;

    player.age = 32;
    player.name = "Bob";
    player.health = 100;

    println("%i", player.age);
    println("%s", player.name);
    println("%i", player.health);
}
```

Field access works on both sides of an assignment:

- Reading: `player.age` yields the field's current value.
- Writing: `player.age = 32;` stores a new value in the field.

The assigned value must match the field's declared type under the language's
strong typing rules.

## Stack allocation

Struct variables are allocated on the stack. A struct variable declaration
without an initializer zero-initializes all fields:

```drift
struct Player player;   /* all fields zero-initialized */
```

There is currently no struct literal or aggregate initializer. Each field must
be assigned individually after declaration.

## Limitations

The following are **not** supported in the current implementation:

- Structs as function parameters or return types.
- Structs containing arrays, other structs (nested struct fields), or nullable
  fields.
- Struct literals or aggregate initialization (`{ ... }`).
- Comparing structs with `==`.
- Methods or associated functions.
- Heap-allocated structs (`struct Player!` is not valid).
- Using structs in the interpreter.

The exact layout, alignment, and padding rules are implementation-defined and
not guaranteed to match C. Do not assume C struct layout.

## Related pages

- [Unions](unions.md)
- [Enums](enums.md)
- [Memory model](../Memory/memory-model.md)
- [Implementation status](../Compiler/implementation-status.md)
