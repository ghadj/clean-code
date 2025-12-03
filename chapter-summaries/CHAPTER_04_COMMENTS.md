# Chapter 4 - Comments

## TL;DR

- Use comments sparingly; prefer clear code.
- When needed, comment the "why", not the "what".
- Remove misleading or redundant comments; refactor instead when possible.

---

## Purpose of Comments

- Explain intent or rationale the code can't express.
- Record trade-offs, constraints, and non-obvious decisions.
- Give concise overviews for complex algorithms.

## Prefer Clean Code Over Comments

- If a comment explains what the code does, refactor the code (rename, extract, simplify).
- Good names and small functions usually remove the need for comments.

## Types of Comments and Guidance

- Legal/attribution: keep minimal.
- Explanation: only for reasons code can't show; focus on the "why." Keep them short.
- Clarification: document non-obvious behavior or external constraints.
- TODO/FIXME: include context and link to an issue when possible.
- Commented-out code: remove it; use version control.

## Bad Comments to Avoid

- Outdated or incorrect comments — worse than none.
- Restating the code (noise) or journal-style notes — use VCS instead.
- Defensive comments that explain obvious code.

## Writing Good Comments

- Explain intent, not mechanics.
- Be concise and focused; update or remove comments as code evolves.

## Alternatives to Comments

- Improve naming and extract functions so code reads like a narrative.
- Capture behavior and edge cases in tests rather than long comments.

## When to Comment

- Record complexity, trade-offs, and interactions with external systems.
- Explain necessary workarounds, with references to bugs or specs.