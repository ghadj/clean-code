# Chapter 7 - Error Handling

## TL;DR

- Use exceptions instead of error codes.
- Don't let error handling obscure the main program flow.
- Never return or pass `null`.

---

## Core Idea

- Error handling matters, but it's a secondary concern.
- Keep it separate from the happy path so both stay readable.

## Key Principles

- **Prefer exceptions over return codes.** Error codes force the caller to check immediately, producing nested `if/else` clutter.
- **Write `try-catch-finally` first.** Starting there defines what the code must handle and stops you forgetting a case.
- **Provide context.** An exception should carry enough information to locate the source. Don't throw generic ones.
- **Define exceptions for the caller's needs.** Domain-specific exception classes let callers handle errors at the right level of abstraction.
- **Don't return `null`.** It pushes work onto every caller and invites `NullPointerException`. Throw, or return a Special Case Object.
- **Don't pass `null`.** It's just as bad, and harder to read.

## Checked Exceptions

Generally discouraged in application development:

- **They violate the Open/Closed Principle.** A new exception forces you to edit working methods up the call stack.
- **Signature changes cascade.** Every intermediate method between throw and catch needs a `throws` clause.
- **Build costs rise.** High-level modules get rebuilt because a low-level detail changed.
- **Worth it only for critical libraries,** where forcing the caller to handle an error is non-negotiable.

## Practical Guidance

- Keep `try` blocks to one or two lines that can actually throw.
- On catch: log it, wrap and rethrow it, or handle it. Pick deliberately.
- Never leave an empty `catch` block. It hides real failures.
- If error handling obscures the business logic, refactor.
- Test error paths like any other code.
