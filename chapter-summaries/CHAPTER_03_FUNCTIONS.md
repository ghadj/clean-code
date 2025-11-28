# Chapter 3 - Functions

## TL;DR

Write small, focused functions that:
- **Do one thing** – each function should have a single, clear responsibility
- **Have descriptive names** – names should reveal intent and action
- **Use minimal arguments** – avoid flag arguments and keep parameter lists short
- **Avoid side effects** – functions should not change state outside their scope
- **Separate error handling** – keep error handling distinct from main logic
- **Abstraction levels** – maintain a single level of abstraction per function
- **Promote readability** – code should be easy to understand and maintain

---

## General Function Principles

### Small Functions

- Functions should be small; ideally, just a few lines long
- Smaller functions are easier to read, test, and modify

### Do One Thing

- Each function should do one thing, and do it well
- If a function does more than one thing, split it into separate functions

### One Level of Abstraction per Function

- Functions should operate at a single level of abstraction
- Mixing high- and low-level operations in one function reduces clarity


## Readability & Communication

### Descriptive Names

- Function names should clearly describe what the function does
- Use verb or verb phrases for function names (e.g., `calculateTotal`, `sendEmail`)
- Avoid generic names like `handleData` or `process`

### Function Length and Structure

- Prefer fewer lines and fewer nested blocks
- Functions should read from top to bottom, like a story


## Arguments and Parameters

### Minimal Arguments

- Fewer arguments make functions easier to understand and use
- Ideal: zero to two arguments; three is acceptable, four or more is a warning sign

### Avoid Flag Arguments

- Boolean flags force functions to do more than one thing
- Split functions instead of using flags

### Argument Order

- Place arguments in a natural, logical order
- Related arguments should be grouped together


## Side Effects

### Avoid Side Effects

- Functions should not change variables or states outside their scope
- Side effects make code harder to reason about and debug

### Output Arguments

- Prefer return values over output arguments
- Output arguments can be confusing and reduce clarity


## Error Handling

### Error Handling is One Thing

- Error handling should be separated from the main logic
- Use exceptions rather than error codes for handling errors

### Extract Error Handling

- Move error handling to its own functions to keep main logic clean


## Function Structure and Formatting

### Command Query Separation

- Functions should either do something (command) or answer something (query), not both

### Prefer Exceptions to Returning Error Codes

- Use exceptions for error handling, not return codes
- Extract **try/catch** blocks into their own functions


## Conceptual Consistency

### Consistent Function Names

- Use consistent naming for similar operations across the codebase
- Avoid synonyms for the same action (e.g., `fetch`, `get`, `retrieve`)

### Function Overloading

- Avoid overloading functions with different behaviors
- Prefer separate, clearly named functions


## Contextual Function Design

### Functions Should Reveal Intent

- The purpose of a function should be clear from its name and signature
- Avoid clever or cryptic implementations

### Organize Functions for Readability

- Group related functions together
- Order functions so that high-level functions appear before low-level details
