# Chapter 7 - Error Handling

## TL;DR

- Use exceptions instead of error codes to keep logic clean.
- Don't let error handling obscure the main program flow.
- Avoid returning or passing `null`.

---

## Core Idea

- Error handling is important, but it's a secondary concern that can easily obscure the primary logic of our code. Clean code separates error handling from the main "happy path" logic, making both easier to understand and maintain.

## Key Principles

- **Prefer Exceptions Over Return Codes:** Error codes force the caller to check for errors immediately, leading to nested `if/else` statements and cluttered code. Exceptions are a cleaner way to separate the error handling from the main logic.
- **Write `try-catch-finally` First:** When writing code that can throw exceptions, start with the `try-catch-finally` block. This helps to define what the code can do and to not forget to handle the errors.
- **Provide Context with Exceptions:** An exception should provide enough context (error message, stack trace) to determine the source of the error. Don't just throw a generic exception.
- **Define Exception Classes in Terms of a Caller's Needs:** Create custom exception classes that are specific to your application's domain. This allows callers to handle exceptions at the right level of abstraction.
- **Don't Return Null:** Returning `null` creates extra work for the caller and can lead to `NullPointerExceptions`. It's better to throw an exception or return a Special Case Object.
- **Don't Pass Null:** Passing `null` into methods is also a bad practice. It can lead to `NullPointerExceptions` and makes the code harder to read.

## Practical Guidance

- Keep your `try` blocks small, ideally with just one or two lines of code that can throw an exception.
- When you catch an exception, you have a few options: log it, wrap it in a custom exception and re-throw it, or handle it and move on.
- Don't have empty `catch` blocks. This is a sign of lazy programming and can hide serious errors.
- Ensure that your error handling logic does not obscure the business logic. If it does, refactor it.
- Test your error handling code just as you would any other code.

## Checked Exceptions
- generally discouraged in modern application development due to several significant drawbacks:

+ Violate Open/Closed Principle (OCP): The core issue is that checked exceptions force you to modify ("open") existing, working code in methods up the call stack just to declare a new exception, breaking the principle that software entities should be closed for modification.

+ Cascading Signature Changes: Throwing a checked exception at a low level forces signature changes (adding a throws clause) in every intermediate method between the throw and the eventual catch block.

+ High Dependency/Build Costs: This ripple effect means that high-level modules must be rebuilt and redeployed solely because a low-level detail changed, even though the high-level code's logic is unaffected.

+ Dependency Costs > Benefits: In general application development, the dependency-related costs and maintenance overhead outweigh the benefits.

+ Limited Use Case: Checked exceptions are sometimes justified only for critical libraries where forcing the consumer to explicitly handle an error is a non-negotiable requirement.