# Chapter 5 - Formatting

## TL;DR

- Make code read like well-punctuated prose.
- Group related concepts; separate unrelated ones with whitespace.
- Use consistent spacing so structure is clear.
- Let formatting communicate intent and aid readability.

---

## Vertical Formatting (Layout)

- Group related lines; separate concerns with blank lines.
- Keep related functions, fields, and helpers together.
- Place high-level abstractions before low-level details.
- Use blank lines to mark separations of concern.

## Horizontal Formatting (Spacing & Alignment)

- Use consistent spacing around operators and after commas.
- Keep simple expressions on one line; break long ones consistently.
- Avoid deep nesting; extract functions when needed.

## File and Project Organization

- Prefer one conceptual unit per file.
- Place imports, constants, and public interfaces near the top; private helpers below.
- Use consistent file names and ordering so readers can find things quickly.

## Readability Rules of Thumb

- Keep lines reasonably short; avoid horizontal scrolling when possible.
- The 80-column (Hollerith) limit is arbitrary; 100–120 columns are acceptable when clearer.
- Favor small functions and early returns to reduce indentation.
- Order code top-to-bottom: high-level flow first, details later.
