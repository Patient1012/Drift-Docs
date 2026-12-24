# Native compiler runtime

The native Drift compiler emits x86-64 or ARM64 assembly and links it with a
small, opt-in C runtime. Programs that do not call standard-library functions
need no Drift runtime objects at all.

> **Status:** The `io` runtime component and `std.io` interface are
> **Implemented** in the native compiler for **Linux x86-64** and verified
> end to end. macOS and Windows runtime linking is not implemented; see
> [implementation status](implementation-status.md). The import syntax and
> runtime layout are implementation features, not part of Spec v0.1.

## Layers

```text
Drift source (import("std.io"); io.println("..."))
  -> std/io.drf              interface prototypes (single source of truth)
  -> compiler frontend       parses prototypes, mangles qualified call names
  -> codegen                 signature-driven call emission
  -> runtime_registry.c      component selection, C compilation, object cache
  -> runtime/io/io.c         portable std.io implementation (C11)
  -> runtime/os/<os>/io.c    OS write boundary
```

Interfaces are declared in `src/std/*.drf` as prototypes with a return type,
qualified name, and typed parameters:

```drift
void io.print(str text);
void io.println(str text);
```

Qualified calls are mangled by replacing `.` with `_` (`io.println` ->
`io_println`), with the platform's usual C symbol prefix applied (Mach-O uses
`_`). Codegen uses the parsed signature rather than a hardcoded function list.

## Component selection and object cache

The compiler registry maps each runtime component to its C source files and
exported mangled symbols:

| Component | Sources (relative to `runtime/`) | Symbols |
| --- | --- | --- |
| `io` | `io/io.c`, `os/<os>/io.c` | `io_print`, `io_println` |

Only components whose exported symbols are actually called are compiled and
linked. An imported interface whose symbol has no registered implementation
produces a compile-time diagnostic naming the component and symbol instead of
an unresolved linker error.

Runtime sources are compiled with the configured C compiler driver (`-std=c11`)
into `<build_dir>/runtime/<target-triple>/`. Cached objects are reused when up
to date and rebuilt when a runtime source or shared header is newer. The
compiler-relative `std/` and `runtime/` directories can be overridden with
`DRIFT_STDLIB_DIR` and `DRIFT_RUNTIME_DIR`.

## C ABI and string ownership

The runtime ABI is declared in `src/runtime/runtime.h`; the OS boundary in
`src/runtime/os/os.h` uses `<stdint.h>` fixed-width types (`int32_t`) and
`<stddef.h>` sizes (`size_t`).

- String literals are static, NUL-terminated byte sequences in read-only data.
  Runtime string parameters are borrowed `const char *` values: the runtime
  never allocates, mutates, or frees them, and the caller retains ownership.
  Explicit string lengths belong to a future string representation milestone.
- `drift_os_write_stdout` and `drift_os_write_stderr` borrow `const void *` and
  write the full byte range, retrying on `EINTR` and partial writes. They
  return `0` on success or `-1` on failure.
- Drift has no exception or recoverable I/O error syntax yet, so a failed
  stdout write or NULL string terminates the process with a diagnostic on
  stderr and a non-zero exit status.

This is separate from heap ownership (`T!`, `free`, `move`), which is checked
at compile time; see [memory model](../Memory/memory-model.md).

## Supported targets

| Target | Runtime components | Status |
| --- | --- | --- |
| `x86_64-linux-gnu` | `io` | Implemented and verified end to end |
| `aarch64-linux-gnu` | — | No aarch64 sysroot available for verification |
| `x86_64-apple-macos`, `arm64-apple-macos` | — | Port not implemented |
| `x86_64-pc-windows-msvc`, `aarch64-pc-windows-msvc` | — | Port not implemented |

Calling `std.io` on an unsupported OS fails `drift build` with a diagnostic
naming the unsupported target OS, rather than emitting an executable with
unresolved symbols. Assembly generation and cross-assembly checks remain
available for the listed targets.

## Planned work

- OS ports for macOS and Windows (including Windows calling-convention
  agreement between generated code and C objects).
- Variadic formatting and additional stdlib components.
- Explicit string lengths in the string representation.

## Related pages

- [Input and output](../LanguageReference/input-output.md)
- [Program structure](../LanguageReference/program-structure.md)
- [Reference compiler architecture](architecture.md)
- [Compile time and runtime](compile-time-and-runtime.md)
- [Implementation status](implementation-status.md)
