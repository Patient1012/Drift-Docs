# Comments

Drift supports single-line and block comments.

> **Status:** Implemented in the interpreter and native compiler.

## Single-line comments

A `//` starts a comment that continues to the end of the line.

```drift
// This is a comment.
i32 x = 5; // This is also a comment.
```

## Block comments

A `/*` starts a comment that ends at the next `*/`.

```drift
/*
   This is a block comment.
   It can span multiple lines.
*/
```

Block comments can appear between statements or expressions:

```drift
i32 total = 1 + /* inline comment */ 2;
```

## Rules and open questions

- Comments are ignored by the compiler.
- An unterminated block comment is a lexical error in the reference
  implementation.
- Nested block comments are **Unspecified**; do not rely on them.
- Documentation comments (`///`, `/** */`) are not defined.
- A `//` or `/*` sequence inside a string or character literal is text, not a
  comment.

## Style guidance

The documentation uses comments to explain *why* code does something, not to
restate the code. Keep comments short and up to date.

```drift
// Compute the player's score before applying the multiplier.
i32 baseScore = hits * 10;
```

## Related pages

- [Basic syntax](syntax.md)
- [Keywords](keywords.md)
