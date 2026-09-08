# Chapter 6 - Objects and Data Structures

## TL;DR

- Objects hide data behind behavior. Data structures expose data and have no behavior.
- Prefer encapsulation and tell-don't-ask.
- Pick the right one for the job. Mixing them gives you the worst of both.

---

## Core Idea

- Objects combine data with the operations on it.
- Data structures expose their fields and let external code do the work.
- Mixing the two weakens encapsulation and produces fragile code.

## Objects

- Encapsulate state and behavior together.
- Follow "tell, don't ask". Callers ask an object to do something, not to hand over its data.
- Avoid exposing fields. Provide intent-revealing methods instead of getters.

## Data Structures

- Simple containers — records, structs, DTOs — that expose fields for other code to process.
- Useful for serialization, transfer, and simple transformations.
- They push the processing logic elsewhere, so keep it in well-named functions.

## Choosing Between Them

- Use objects when you need invariants, behavior, or encapsulation. Keep them small and focused.
- Use data structures for simple representations and efficient bulk operations.
- Keep the boundary between the two explicit.

## The Law of Demeter

- Talk only to your immediate collaborators, not to objects reached through another object.
- Avoid train wrecks like `a.b().c().d()`. They break encapsulation.
- Provide a higher-level method or a local adapter instead.
- Chains on pure data structures matter less. There's no encapsulation to violate.
