# Reference compiler architecture

This page describes the architecture of the reference Drift implementations. It
is informational: the language specification, not this page, defines Drift
semantics.

> **Status:** The interpreter and native compiler pipelines are **Implemented**
> for their respective supported subsets. This page records how they work, not
> which language features are complete. See
> [implementation status](implementation-status.md).

## Shared frontend

Both reference implementations share a lexer, parser, and AST:

```text
.drf source
    |
    v
Lexer
    |
    v
Tokens
    |
    v
Parser
    |
    v
AST
    |
    +-----------------------------+
    |                             |
    v                             v
Interpreter pipeline          Native compiler pipeline
```

The shared frontend is why both implementations agree on basic syntax such as
declarations, function declarations, expressions, and control-flow keywords.
They differ in semantic strictness and runtime support.

## Interpreter pipeline

```text
AST
 |
 v
Semantic analyser (limited)
 |
 v
Interpreter
 |
 v
Runtime environments and values
```

The reference interpreter:

- Lexes and parses the source.
- Runs a semantic-analysis phase that is currently a placeholder.
- Registers top-level functions before execution.
- Executes top-level statements and then a case-insensitive zero-parameter
  `main`, if present.
- Stores variables in environments with parent links, giving block and function
  scope.
- Evaluates expressions at runtime.
- Reports lexical, parser, and runtime diagnostics with source locations.
- Supports `println` and format specifiers.

The interpreter is the broader implementation: it supports strings, I/O, and
top-level statements that the native compiler does not.

## Native compiler pipeline

```text
AST
 |
 v
Import resolution and .drf interface loading
 |
 v
Semantic analysis (ownership/lifetime, compiler-specific)
 |
 v
x86-64 or ARM64 assembly generation
 |
 v
Assembler (program object)
 |
 v
Runtime component selection, C compilation, and object cache
 |
 v
Native linking (C compiler driver)
 |
 v
Executable
```

The native compiler (written in C11):

- Reuses the shared frontend.
- Resolves `import("std.io");` and loads function prototypes from `std/*.drf`
  as the single source of truth for stdlib signatures.
- Performs a compiler-specific semantic pass that resolves types, scopes,
  variables, calls, constness, and ownership/lifetime diagnostics.
- Emits x86-64 or ARM64 assembly, selecting the instruction dialect by target
  OS and architecture.
- Assembles the program object and passes it, plus any needed runtime objects,
  to a C compiler driver for linking.
- Supports a deliberately restricted subset: scalar types, string literals,
  declarations, arithmetic, comparisons, `if`/`elif`/`else`, `while`, `for`,
  `defer`, functions, recursion, pointers, heap-owned scalars, structs, and a
  `main` entry point.
- Rejects unsupported features with diagnostics instead of compiling them
  incorrectly.

The interpreter remains the broader implementation for `println` with format
specifiers, top-level statements, string concatenation, and arrays. The native
compiler provides terminal output through `std.io` instead of built-in
`println`; see [native compiler runtime](runtime.md) for its opt-in C runtime
and supported targets.

## Diagnostics

Both implementations report source-located diagnostics in the form:

```text
file:line:column: error: message
```

The native compiler also reports toolchain failures with the failed command and
its output. See [error handling](../LanguageReference/error-handling.md).

## Why implementation details matter

A pipeline can support a feature internally before it is reachable from source.
For example:

- The interpreter has AST and runtime nodes for two-dimensional arrays, but its
  parser cannot currently produce them.
- The native compiler can emit LLVM for integer widths that the specification
  describes, but it rejects arrays and strings.
- The interpreter coerces some numeric assignments even though the language is
  designed around zero implicit conversions.

These are reasons to read [implementation status](implementation-status.md)
rather than inferring language support from the presence of a class or keyword.

## Related pages

- [Compile time and runtime](compile-time-and-runtime.md)
- [Native compiler runtime](runtime.md)
- [Implementation status](implementation-status.md)
- [Documentation status](../status.md)
- [Program structure](../LanguageReference/program-structure.md)
