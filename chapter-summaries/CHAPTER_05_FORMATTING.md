# Chapter 5 - Formatting

## TL;DR

- Make code read like well-punctuated prose.
- Group related concepts. Separate unrelated ones with whitespace.
- Use consistent spacing so structure is clear.
- Let formatting communicate intent.

---

## Core Idea

- Formatting is communication, not decoration.
- The team agrees on one style and applies it everywhere, so readers spend attention on logic rather than layout.

## Vertical Formatting

- Use blank lines to separate concerns. Group related lines together.
- Keep related functions, fields, and helpers close.
- Place high-level abstractions before low-level details.

## Horizontal Formatting

- Space consistently around operators and after commas.
- Keep simple expressions on one line. Break long ones the same way every time.
- Avoid deep nesting. Extract a function instead.

## File and Project Organization

- Prefer one conceptual unit per file.
- Put imports, constants, and public interfaces near the top. Private helpers below.
- Use consistent file names and ordering so readers can find things.

## Rules of Thumb

- Keep lines short enough to avoid horizontal scrolling.
- The 80-column limit is arbitrary. 100–120 is fine when it reads better.
- Favor small functions and early returns to reduce indentation.
- Order code top-to-bottom: high-level flow first, details later.
