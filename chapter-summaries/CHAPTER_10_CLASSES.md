# Chapter 10 - Classes

## TL;DR

- Classes should be small, measured in responsibilities rather than lines.
- One class, one reason to change.
- Cohesion is the signal. When it drops, split the class.
- Organize and isolate for change, so features get added rather than edited in.

---

## Organize and Encapsulate

- Order: public static constants, private static variables, private instance variables, then public methods.
- Put a private helper directly below the method that calls it. The class reads top-down.
- Keep everything private by default. Relaxing access for a test is a last resort — but tests still rule.

## Keep Classes Small

- The first rule is that classes should be small. The second is that they should be smaller.
- With functions we counted lines. With classes we count responsibilities.
- Try describing the class in 25 words without "if", "and", "or", or "but". Names like `Processor` or `Manager` mean you couldn't.

## Single Responsibility Principle

- A class should have one, and only one, reason to change.
- It's widely quoted and rarely applied, because "make it work" and "make it clean" are separate jobs and most people stop after the first.
- Aim for many small classes, each with one responsibility and a few collaborators.

## Cohesion

- A class is cohesive when its methods use its instance variables. The more, the better.
- Splitting a big function usually promotes locals to fields, which lowers cohesion.
- That drop is the signal: the class is really several classes. Split it.

## Organize and Isolate for Change

- Structure classes so a new requirement adds code rather than editing working code. That's the Open/Closed Principle.
- A `Sql` class handling every statement must be reopened for each new one. Split it into `SelectSql`, `InsertSql`, and the rest.
- Depend on abstractions, not concrete details — the Dependency Inversion Principle. A `Portfolio` calling `TokyoStockExchange` can't be tested, so introduce a `StockExchange` interface and inject a test double.
