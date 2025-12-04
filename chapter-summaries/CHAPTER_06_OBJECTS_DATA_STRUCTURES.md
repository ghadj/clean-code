# Chapter 6 - Objects and Data Structures

## TL;DR

- Distinguish objects (encapsulate behavior with data) from data structures (expose data without behavior).
- Prefer encapsulation and tell-don't-ask; use data structures for simple, passive bags of values.
- Choose the right abstraction for the task: sometimes objects, sometimes data structures.

---

## Core Idea

- Objects combine data and the operations on that data; data structures expose their fields and let external code operate on them.
- Mixing the two weakens encapsulation and leads to fragile, hard-to-maintain code.

## Objects

- Encapsulate state and behavior together; provide methods that operate on the object's own data.
- Promote information hiding and local reasoning; callers ask an object to do something rather than asking for data.
- Follow "tell, don't ask" — prefer commands over queries that expose internals.

## Data Structures

- Simple containers (records/structs/DTOs) that expose data fields for other code to process.
- Useful for serialization, data transfer, and simple transformations, but they place processing logic elsewhere.

## Choosing Between Them

- Use objects when you need invariants, behavior, or encapsulation.
- Use data structures when you need simple, language-agnostic representations or efficient bulk operations.
- Keep the boundary between the two explicit and minimize accidental mixing.

## Practical Guidance

- Prefer small, focused classes with clear responsibilities.
- Avoid exposing internal fields; provide intent-revealing methods instead of getters when possible.
- When using data structures, keep transformation logic in well-named functions or modules.
- Avoid "train-wrecks" (long chained calls like `a.b().c().d()`); they break encapsulation—provide higher-level methods or local adapters instead.
