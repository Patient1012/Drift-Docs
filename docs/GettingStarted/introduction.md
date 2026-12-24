# Introduction to Drift

Drift is a statically and explicitly typed programming language. It uses
C-style syntax while keeping the language rules small, explicit, and
predictable. Drift source files use the `.drf` extension.

> **Status:** Implemented (core language subset); see
> [implementation status](../Compiler/implementation-status.md).

## Design principles

The Drift specification states the following principles:

- Strong static typing.
- Explicit declarations.
- Predictable behaviour.
- Minimal syntax.
- C-style control flow.
- Readable source code.
- Zero implicit type conversions.

These principles are the basis for the rest of the documentation. In
particular, Drift is not a dynamically typed language and does not infer types
for declarations.

## A first look

```drift
void main()
{
    i32 total = 2 + 3;
    println("Total: %i", total);
}
```

The example declares a zero-parameter `main` function. The reference
interpreter runs `main` automatically after any top-level statements. It also
supports `println` and its format specifiers. The native compiler currently
rejects `println`, so this exact program is interpreter-only. The
[implementation status table](../Compiler/implementation-status.md) records
that difference.

## How this documentation is organised

- [Getting Started](hello-world.md) covers the first program and basic workflow.
- [Language Reference](../LanguageReference/syntax.md) describes syntax and
  general language rules.
- [Types](../Types/integers.md) documents primitive and proposed types.
- [Control Flow](../ControlFlow/if.md) covers conditionals and loops.
- [Data Structures](../DataStructures/fixed-arrays.md) covers arrays, structs,
  enums, hash maps, lists, and matrices.
- [Memory](../Memory/memory-model.md) explains the stack and heap design,
  including heap-owned scalars (`!`) and explicit pointers (`*`).
- [Compiler](../Compiler/architecture.md) describes the reference pipeline and
  the difference between compile-time and runtime behaviour.

## Normative sources and implementation evidence

The documentation is based on:

1. The Drift language specification (version 0.1 draft).
2. The reference Drift interpreter.
3. The native Drift compiler.

The specification is authoritative for intended language behaviour. The
implementations provide evidence for what currently works, but they are not the
specification. Where the two disagree, both positions are recorded and the
disagreement is marked **Verification needed**.

Several areas are recorded in this documentation but are *not* part of the
version 0.1 specification or either implementation. They include nullable types
(`?`), dynamic arrays (`[!]`), unions, enums, hash maps, lists, and matrices.
Heap-owned scalars (`!`) and explicit pointers (`*`) are implemented in the
native compiler but are not part of the version 0.1 specification. These pages
are deliberately explicit about what is designed, what is implemented, and what
remains open.

## Where to go next

1. Read [Hello, World](hello-world.md).
2. Learn [basic syntax](../LanguageReference/syntax.md).
3. Check the [documentation status guide](../status.md).
4. Consult the [implementation status table](../Compiler/implementation-status.md)
   before relying on a feature.
