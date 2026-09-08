# Chapter 15 - JUnit Internals

## TL;DR

- A case study: refactoring `ComparisonCompactor`, an already-good class from JUnit itself.
- No module is immune to improvement, not even code by acknowledged masters.
- The Boy Scout Rule in practice: leave the code cleaner than you found it.
- Refactoring is iterative trial and error. Some steps get backed out.

---

## The Case Study

- `ComparisonCompactor` builds the readable diff you see when a JUnit string assertion fails, like `...ba[c]d...`.
- It's a compact class with a few methods and a handful of fields. It is not bad code.
- Most reviewers would approve it without comment. The chapter improves it anyway.

## The Refactoring Moves

- **Strip encoding prefixes.** `fExpected` becomes `expected`. The `f` convention is noise in a modern IDE.
- **Extract explanatory methods.** A compound `if` becomes a named predicate. Intent replaces mechanics.
- **Prefer positives to negatives.** `shouldNotCompact()` inverted to `canBeCompacted()` reads faster at the call site.
- **Rename for accuracy.** A method named `compact` that sometimes doesn't compact is lying. It became `formatCompactedComparison`.
- **Make temporal coupling explicit.** Some methods only worked in a particular order, enforced by nothing. Pass each result into the next step instead.
- **Split functions doing two things.** One method both computed a value and stored it in a field. Separating them removed a class of ordering bug.
- **Restructure to read top-down,** with helpers below their callers.
- The result has more, smaller methods and fewer fields — and the remaining fields are genuinely shared state.

## Lessons

- Everything can be improved. If a class this careful has this much room, so does yours.
- Check in each module a little cleaner than you checked it out. That's sustainable; a cleanup sprint isn't.
- Refactoring is a loop, not a checklist. Each fix exposes the next one.
- Expect to revert some changes. Green tests are what make that affordable.
