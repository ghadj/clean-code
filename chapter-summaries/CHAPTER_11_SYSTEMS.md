# Chapter 11 - Systems

## TL;DR

- Separate constructing a system from using it.
- Push wiring into `main`, a factory, or a DI container.
- Architectures can't be designed right up front. Grow them incrementally.
- Keep cross-cutting concerns modular and defer decisions as long as you can.

---

## Separate Construction from Use

- Building objects and using them are different concerns. Mixing them scatters startup logic everywhere.
- The lazy-init idiom (`if (x == null) x = new X();`) is the usual offender. It hardcodes a dependency and blocks testing.
- Move construction to `main`. It builds the object graph and hands it over. All arrows point toward the application.
- Use a factory when the application must control *when* an object is created. `main` still picks the type.
- Dependency injection goes further: the object stays passive and the container supplies what it needs.

## Grow the Architecture

- Systems are never built right the first time. Implement today's stories, then refactor and expand.
- Think of a city. It works through layered, modular components, and nobody designed it all at once.
- Software can grow the same way, but only if concerns are properly separated.
- Skip Big Design Up Front. It commits you before you have the information, then resists the change that information brings.

## Cross-Cutting Concerns

- Persistence, security, transactions, and logging cut across object boundaries.
- Hand-implementing them in every class produces exactly the duplication you're avoiding.
- Options in Java: proxies for simple cases, Spring or JBoss AOP for pure-Java aspects, AspectJ for full power.
- The general lesson outlives AOP: keep the concern in one place, and keep domain code unaware of it.

## Decisions, Standards, and DSLs

- Decentralize decisions. Push them to the people closest to the problem.
- Defer them to the last responsible moment, when you know the most.
- Adopt a standard only when it adds demonstrable value, not to look professional.
- A domain-specific language shrinks the gap between the expert's words and the code.
- At every level, use the simplest thing that can possibly work.
