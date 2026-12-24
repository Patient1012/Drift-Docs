# Program structure and the entry point

Drift source files contain declarations and, in the interpreter, top-level
statements. The entry point is a function named `main`.

> **Status:** The interpreter's entry-point behaviour is **Implemented**. The
> native compiler's stricter entry-point rules are also **Implemented**. The
> two implementations differ; see
> [implementation status](../Compiler/implementation-status.md).

## Source file

A Drift program is stored in a `.drf` file. The specification does not define
modules, packages, or imports yet, so a program is currently a single source
file from the language's point of view.

## Top-level declarations

Functions are declared at the top level:

```drift
i32 add(i32 a, i32 b)
{
    return a + b;
}

void main()
{
    println("%i", add(2, 3));
}
```

The native compiler requires the file to contain only function declarations.
The interpreter also executes top-level statements, including variable
declarations, before running `main`.

> **Status:** Top-level statements and global variables are **Unspecified** as
> language features. The interpreter's support is an implementation difference.
> The native compiler deliberately rejects them. Write portable examples with
> functions only.

## The `main` function

A zero-parameter function named `main` is the entry point. The name is matched
case-insensitively, so `main`, `Main`, and `mAin` are all recognised.

The specification's rule:

- `main` runs automatically after any top-level statements.
- Calling `main` explicitly does not run it a second time.
- A `main` that is invoked automatically must take no parameters.
- A `main` with parameters must be called explicitly with arguments.
- Declaring two functions whose names differ only by case is an error.

### Interpreter rules

The reference interpreter:

- Finds a case-insensitive `main`.
- Requires the automatically invoked `main` to have no parameters.
- Allows top-level statements before it.
- Supports a return value from `main`, but does not use it as the process exit
  status in the same way as the native compiler.

### Native compiler rules

The native compiler:

- Requires exactly one case-insensitive `main`.
- Requires the entry point to have no parameters.
- Allows a return type of `void`, `bool`, `char`, or an integer type.
- Rejects floating-point and string entry-point return types.
- Converts the Drift return value to the host process exit code.
- Rejects top-level statements and global variables.

For a native executable, the process exit code is derived from the returned
value. On POSIX systems the operating system truncates the result to its low
eight bits. Do not use this as a general-purpose output mechanism.

## Minimal complete programs

A native-compatible entry point:

```drift
i32 main()
{
    return 42;
}
```

An interpreter-oriented entry point:

```drift
void main()
{
    println("Hello, Drift!");
}
```

The native equivalent using the `std.io` extension:

```drift
import("std.io");

void main() {
    io.println("Hello, Drift!");
}
```

## Imports, modules, and the native standard library

Modules, packages, and multi-file compilation are **Planned** features in the
specification; there is no established import syntax or namespacing rule in
Spec v0.1.

As an implementation-specific extension, the native compiler accepts
`import("std.io");` statements at the top of a source file before function
declarations. Imported interfaces are read from `.drf` prototype files in the
compiler's `std/` directory (or `DRIFT_STDLIB_DIR`), and only the runtime
components whose symbols are called are compiled and linked:

```drift
import("std.io");

void main() {
    io.println("Hello, world!");
}
```

> **Status:** `import("std.io")` and the `io` component are **Implemented** in
> the native compiler for Linux x86-64. See
> [input and output](input-output.md) and
> [native compiler runtime](../Compiler/runtime.md).

## Related pages

- [Functions](functions.md)
- [Variables](variables.md)
- [Compile time and runtime](../Compiler/compile-time-and-runtime.md)
- [Implementation status](../Compiler/implementation-status.md)
