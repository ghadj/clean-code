# Chapter 12 - Emergence

## TL;DR

- Kent Beck's four rules of simple design, in priority order.
- Runs all the tests, no duplication, expresses intent, minimal classes and methods.
- Follow them relentlessly and good design emerges instead of being imposed.
- Rules 2–4 are applied during refactoring. Rule 1 is what makes that safe.

---

## Core Idea

- Good design doesn't require an up-front designer's vision.
- Apply four simple rules and the structure — SRP, DIP, low coupling, high cohesion — appears on its own.

## Rule 1: Runs All the Tests

- A system that can't be verified can't be trusted, however elegant it looks.
- Testability is a design force, not a side benefit. It pushes you toward SRP and toward depending on abstractions.
- Having tests is what enables the next three rules. You can only refactor hard if you can prove you didn't break anything.

## Rule 2: Contains No Duplication

- Duplication is the primary enemy of good design. Extra work, extra risk, no added value.
- It comes in forms: identical lines, similar lines, and code saying the same thing in a different shape.
- Use TEMPLATE METHOD for higher-level duplication: shared algorithm in the base, varying steps in the derivatives.
- Small removals compound. One extraction reveals the next.

## Rule 3: Expresses the Intent of the Programmer

- Most of a project's cost is maintenance, and the maintainer isn't the author.
- Choose good names. A well-named thing shouldn't surprise the reader, and standard nomenclature like `...Visitor` communicates a whole design.
- Keep functions and classes small. Small things are easier to name.
- Write good unit tests. They're documentation by example.

## Rule 4: Minimizes Classes and Methods

- This one counterbalances the others, which can otherwise produce a swarm of tiny classes. Guard against dogma: an interface for every class is ceremony, not design.
- Lowest priority of the four. It never justifies dropping tests, keeping duplication, or hiding intent.
