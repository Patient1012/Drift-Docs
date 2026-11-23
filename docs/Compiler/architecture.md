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
Semantic analysis (compiler-specific)
 |
 v
Semantic model
 |
 v
LLVM IR generation
 |
 v
clang verification and object emission
 |
 v
Native linking
 |
 v
Executable
```

The native compiler:

- Reuses the shared frontend.
- Performs a compiler-specific semantic pass that resolves types, scopes,
  variables, calls, constness, and supported statements.
- Emits textual LLVM IR.
- Uses clang to verify the module, produce an object file, and link the host
  executable.
- Supports a deliberately restricted subset: scalar types, declarations,
  arithmetic, comparisons, `if`/`elif`/`else`, `while`, functions, recursion,
  and a `main` entry point.
- Rejects unsupported features with diagnostics instead of compiling them
  incorrectly.

> **Verification needed:** This description is based on the native compiler's
> architecture documentation. The compiler source was not present in the local
> checkout used for this documentation review, so its implementation status
> should be confirmed against the source and test suite.

The native compiler does not support `println`, strings, arrays, `switch`,
`for`, global variables, top-level statements, logical `&&`/`||`, the planned
`as` casts, or a standard library.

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
- [Implementation status](implementation-status.md)
- [Documentation status](../status.md)
- [Program structure](../LanguageReference/program-structure.md)
