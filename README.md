# Drift Docs

Drift is a statically and explicitly typed programming language with C-style
syntax. It is designed around strong typing, explicit declarations, predictable
behaviour, minimal syntax, and readable source code. Drift source files use the
`.drf` extension.

This repository is the official documentation for Drift. It describes the
language as it is designed today, records where the design is still
unspecified, and distinguishes the normative language specification from the
behaviour of the reference implementations.

> **The documentation is not a checklist of implemented features.** A feature
> can be documented here because it is part of the design while still being
> unavailable in the compiler. Every feature page states its status, and
> [the implementation status table](docs/Compiler/implementation-status.md)
> records what the reference implementations currently support.

## Where to start

If you are new to Drift, read these pages in order:

1. [Introduction](docs/GettingStarted/introduction.md)
2. [Hello, World](docs/GettingStarted/hello-world.md)
3. [Basic syntax](docs/LanguageReference/syntax.md)
4. [Documentation status guide](docs/status.md)

If you are looking for a specific language feature, use the documentation map
below. If you are checking whether a feature exists in the compiler, start with
the [implementation status table](docs/Compiler/implementation-status.md).

## Documentation map

| Section | Contents |
| --- | --- |
| [Getting Started](docs/GettingStarted/) | What Drift is, a first program, and how to read the documentation. |
| [Language Reference](docs/LanguageReference/) | Syntax, variables, constants, functions, operators, scope, keywords, comments, conversions, and diagnostics. |
| [Types](docs/Types/) | Integer, floating-point, string, boolean, character, and nullable types. |
| [Control Flow](docs/ControlFlow/) | `if`, `elif`, `else`, `switch`, and loops. |
| [Data Structures](docs/DataStructures/) | Fixed and dynamic arrays, structs, unions, enums, hash maps, lists, and matrices. |
| [Memory](docs/Memory/) | Stack and heap concepts, the `!` allocation syntax, and pointers. |
| [Compiler](docs/Compiler/) | Reference architecture, compile-time versus runtime behaviour, the native runtime, and implementation status. |
| [Examples](examples/) | Runnable examples that use features supported by a reference implementation, with the target noted in each example. |

## Documentation status

Drift's design is still evolving. Pages use five status labels:

- **Implemented** — available in a reference implementation.
- **Experimental** — implemented but likely to change.
- **Planned** — designed but not implemented.
- **Unspecified** — behaviour has not been formally established.
- **Deprecated** — being phased out.

The labels are defined and explained in [the status guide](docs/status.md).
Features that still need compiler verification are marked explicitly rather
than presented as fact.

## Contributing

Corrections, clarifications, examples, and suggestions are welcome. When
contributing:

- Prefer the authoritative language specification over implementation
  accidents.
- Do not invent syntax or behaviour that has not been established.
- Mark unresolved behaviour as **Unspecified** or **Verification needed**.
- Keep code examples syntactically consistent with Drift, not C or C++.
- Update internal links when moving or renaming a page.
- Keep status labels and the implementation status table accurate.

## Licence

Drift is licensed under the GNU General Public License, version 3 (GPL-3.0).
See <https://www.gnu.org/licenses/gpl-3.0.html> for the licence text.
