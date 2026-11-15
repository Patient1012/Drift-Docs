# Documentation status guide

Drift's documentation distinguishes between language design, implementation
status, and behaviour that has not been decided yet. This page defines the
labels used throughout the documentation.

## Status labels

| Status | Meaning | What it tells you |
| --- | --- | --- |
| **Implemented** | Available in at least one reference implementation and backed by source, tests, or a verified example. | You can use it, subject to the implementation notes on the page. |
| **Experimental** | Implemented, but the syntax or semantics may change. | Prefer stable alternatives in long-lived code. |
| **Planned** | Designed or proposed, but not implemented. | Do not assume it compiles or runs today. |
| **Unspecified** | The language design has not formally established the behaviour. | Do not treat examples as normative. The question is open. |
| **Deprecated** | Being phased out. | Avoid it in new code and expect migration guidance. |

A page can describe several related features, so it may contain more than one
status label. The label applies to the feature it is attached to, not to the
whole page.

## Implementation status is separate from language status

A feature can be:

- specified and implemented;
- specified but not implemented;
- not specified but present in an implementation;
- neither specified nor implemented.

The documentation records both dimensions. The
[implementation status table](Compiler/implementation-status.md) lists the
reference implementations separately. A feature marked **Planned** in the
language documentation must not be described as available merely because a
parser recognises a keyword.

"Implemented" is only used when there is evidence in the reference source,
tests, or a verified example. The reference implementations used as evidence are
the Drift interpreter and the native Drift compiler. Where their behaviour
differs, both behaviours are recorded instead of choosing one silently. The
evidence caveat for native-compiler rows is documented in the
[implementation status table](Compiler/implementation-status.md).

## "Verification needed" and "Unspecified"

- **Unspecified** means no authoritative decision has been recorded. The page
  may describe the open question but must not present an answer as language
  semantics.
- **Verification needed** means a behaviour appears in an implementation or a
  design note but has not been confirmed against the specification or a test.

These labels are intentionally conservative. If a claim cannot be supported,
the documentation should say so.

## A note on code examples

Examples are written in Drift, not C or C++. Drift resembles C syntactically,
but its types, memory model, and control flow are not automatically the same as
C's. Examples that illustrate planned or unspecified syntax are clearly marked
and are not presented as runnable programs.
