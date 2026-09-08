# Chapter 3 - Functions

## TL;DR

- Write small, focused functions that do one thing.
- Use descriptive names and minimal arguments.
- Avoid side effects. Separate error handling from main logic.
- Keep one level of abstraction per function.

---

## Keep Them Small

- Very small functions are easier to read, test, and change.
- Minimize nesting so the function reads top-to-bottom.
- Favor early returns over deep indentation.

## Do One Thing

- Each function gets a single responsibility. Split the ones that don't.
- Keep every statement at one level of abstraction. Don't mix details with high-level logic.
- Group related functions. Place high-level ones before their helpers.

## Name Them Well

- Use verb phrases that reveal intent, like `calculateTotal`. Avoid vague names like `process`.
- The name and signature should convey purpose without cleverness.
- Use the same verb for the same operation across the codebase.

## Arguments

- Aim for 0–2 arguments. Three is acceptable. Four or more is a warning.
- Don't use boolean flags to switch behavior. Split into separate functions.
- Order arguments naturally and group related ones. Avoid overloading.

## Side Effects and Errors

- Don't mutate external state. Return values instead of modifying output parameters.
- Command-query separation: a function either does something or answers something, never both.
- Prefer exceptions to error codes, which force the caller to check inline. Extract **try/catch** into its own function; error handling is one thing.
