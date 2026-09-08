# Chapter 9 - Unit Tests

## TL;DR

- TDD isn't about writing tests first. It's about designing code through tests.
- Test code is as important as production code. Both must be clean.
- Duplication is the enemy of clean tests.
- **F.I.R.S.T.** keeps tests fast, isolated, and trustworthy.

---

## Core Idea

- Dirty tests are worse than no tests. They rot, become a burden, and eventually get thrown away.
- When they go, so does your ability to change production code safely.
- So hold test code to the same standard as production code.

## The Three Laws of TDD

- **First Law:** don't write production code until you have a failing unit test.
- **Second Law:** don't write more of a unit test than is sufficient to fail. Not compiling is failing.
- **Third Law:** don't write more production code than is sufficient to pass the failing test.
- The cycle runs about thirty seconds. Tests and production code grow together.

## What Makes a Clean Test

- Readability is the whole game. Prioritize it above everything else.
- Use build-operate-check (given/when/then) so each test reads in three obvious parts.
- Build a domain-specific testing language, so tests express intent instead of mechanics.
- One concept per test. Not strictly one assert, but one idea.
- Remove duplication with the TEMPLATE METHOD pattern: `given`/`when` in a base class, `then` in the derivatives.
- Or use a separate test class, with `@Before` for setup and the `when` logic in each `@Test`.

## F.I.R.S.T.

- **Fast** — slow tests get run less often, so problems surface late and the code rots.
- **Independent** — no test depends on another. Any order, any subset, no cascading failures.
- **Repeatable** — they pass in any environment: dev, QA, production, offline.
- **Self-Validating** — pass or fail, nothing else. No reading logs, no comparing files by hand.
- **Timely** — write each test just before the code that passes it. Test afterwards and you'll find code that can't be tested.
