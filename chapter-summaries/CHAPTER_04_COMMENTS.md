# Chapter 4 - Comments

## TL;DR

Use comments sparingly — well-written code should minimize the need for them. When comments are necessary, make them clear, up-to-date, and explanatory (the "why"), not a substitute for poor naming or design. Remove misleading or redundant comments and prefer refactoring code to make intent obvious.

---

## Purpose of Comments

- Explain intent or rationale that code cannot express (the why).
- Record non-obvious decisions, trade-offs, or constraints.
- Provide high-level overviews for complicated algorithms or protocols.

## Prefer Clean Code Over Comments

- If a comment is required to explain what the code does, the code should be refactored: rename variables/functions, extract methods, or simplify logic.
- Good names and small, focused functions often eliminate the need for explanatory comments.

## Types of Comments and Guidance

- Legal or Attribution Comments: Keep minimal; unrelated legal boilerplate is noise.
- Explanation Comments: Only when the reasoning can't be encoded in code; focus on the "why." Keep them short and factual.
- Clarification Comments: Use when you must document non-obvious behavior, algorithmic choices, or external constraints.
- TODO/FIXME Comments: Use sparingly and attach context and owner; preferably link to an issue tracker.
- Commented-Out Code: Remove it — source control preserves history.

## Bad Comments to Avoid

- Lies: Outdated or incorrect comments are worse than none.
- Noise: Comments that restate the code (e.g., "increments i by 1") add clutter.
- Journal Comments: Chronological notes about small changes belong in version control, not inline.
- Defensive Comments: Comments that explain obvious implementation details are unnecessary.

## Writing Good Comments

- Explain intent, not mechanics: describe why something exists or why a particular approach was chosen.
- Keep comments concise and focused on the decision or limitation they document.
- Maintain comments: update or remove them when code changes.

## Alternatives to Comments

- Improve naming: choose intention-revealing names for functions, classes, and variables.
- Extract functions: give descriptive names to blocks of logic so the code reads like a narrative.
- Add tests: express behavior and edge cases in tests rather than long explanatory comments.

## When to Comment

- Document algorithmic complexity or trade-offs that would be expensive or risky to re-create later.
- Note interactions with external systems, contracts, or data formats.
- Record why a non-obvious workaround or hack is necessary, including references to bug IDs or specs.