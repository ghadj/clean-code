# Chapter 4 - Comments

## TL;DR

- Use comments sparingly. Prefer clear code.
- When you need one, comment the "why", not the "what".
- Remove misleading or redundant comments. Refactor instead.

---

## Core Idea

- A comment admits the code failed to explain itself.
- Sometimes that admission is honest. Usually it means the code should be rewritten.

## Prefer Clean Code Over Comments

- If a comment explains what the code does, refactor instead: rename, extract, simplify.
- Good names and small functions remove most of the need for comments.

## When a Comment Earns Its Place

- Explaining intent or rationale the code can't express.
- Recording trade-offs, constraints, and non-obvious decisions.
- Giving a concise overview of a complex algorithm.
- Documenting edge cases, external constraints, or a workaround — with a reference to the bug or spec.
- Legal notices, kept minimal. TODO/FIXME, with context and an issue link.

## Bad Comments to Avoid

- Outdated or incorrect comments. Worse than none.
- Comments that restate the code.
- Defensive comments on obvious code.
- Journal-style notes and commented-out code. Version control remembers both.

## Alternatives to Comments

- Improve naming and extract functions so the code reads like a narrative.
- Capture behavior and edge cases in tests, not in prose.
- Keep the comments you do write short, and update them as the code changes.
