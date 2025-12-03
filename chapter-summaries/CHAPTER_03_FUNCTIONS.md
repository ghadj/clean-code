# Chapter 3 - Functions

## TL;DR

- Write small, focused functions that do one thing.
- Use descriptive names and minimal arguments.
- Avoid side effects; separate error handling from main logic.
- Keep one level of abstraction per function to aid readability.

---

## General Function Principles

### Small Functions

- Prefer very small functions — they are easier to read, test, and change.

### Do One Thing

- Each function should have a single responsibility; split functions that do multiple tasks.

### One Level of Abstraction per Function

- Keep each function at one abstraction level — don't mix details with high-level logic.


## Readability & Communication

### Descriptive Names

- Use verb phrases that reveal intent (e.g., `calculateTotal`). Avoid vague names like `process`.

### Function Length and Structure

- Keep functions short with minimal nesting so they read top-to-bottom.


## Arguments and Parameters

### Minimal Arguments

- Aim for 0–2 arguments; 3 is acceptable; 4+ is a warning.

### Avoid Flag Arguments

- Don't use boolean flags to change behavior; split into separate functions.

### Argument Order

- Place arguments in a natural, logical order
- Related arguments should be grouped together


## Side Effects

### Avoid Side Effects

- Avoid mutating external state; prefer pure functions and explicit returns.

### Output Arguments

- Return values instead of modifying output parameters.


## Error Handling

### Error Handling

- Separate error handling from core logic; prefer exceptions over error codes.

### Extract Error Handling

- Move error handling to its own functions to keep main logic clean


## Function Structure and Formatting

### Command-Query Separation

- A function should either perform an action or return data, not both.

### Prefer Exceptions to Returning Error Codes

- Use exceptions for error handling, not return codes
- Extract **try/catch** blocks into their own functions


## Conceptual Consistency

### Consistent Function Names

- Use the same verb for the same operation across the codebase.

### Function Overloading

- Avoid overloading; prefer separate, clearly named functions.


## Contextual Function Design

### Functions Should Reveal Intent

- Ensure the name and signature convey purpose; avoid cleverness that obscures meaning.

### Organize Functions for Readability

- Group related functions and place high-level functions before low-level helpers.
