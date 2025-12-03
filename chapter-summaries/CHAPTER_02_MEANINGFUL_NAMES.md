# Chapter 2 - Meaningful Names

## TL;DR

- Use intention-revealing names that explain purpose and usage.
- Prefer pronounceable, searchable names over single letters.
- Avoid redundant words or type encodings; be consistent across the codebase.

---

## General Naming Principles

### Use Intention-Revealing Names

Names should answer: why it exists, what it does, and how it's used.

- If a name needs a comment, rename it. Example: prefer `elapsedTimeInDays` to `d`.

### Avoid Disinformation

-- Avoid words that mislead (e.g., don't call a non-list `accountList`).
-- Avoid visually similar names (they confuse readers).
-- Avoid `l` and `O` as variable names; they resemble `1` and `0`.

### Make Meaningful Distinctions

- Avoid "noise words" that add no value
  - If you have a class named `Product`, creating another called `ProductInfo` or `ProductData` provides no distinct meaning
- Number-series naming (e.g., `a1`, `a2`, `a3`) is non-informative
  - Names should provide clues about the author's intention
- Redundant words like `Variable`, `Object`, or `String` in a name (e.g., `nameString`) are unnecessary


## Readability & Communication

### Use Pronounceable Names

- Choose names you can say and search for (e.g., `generationTimestamp`, not `genymdhms`).

### Use Searchable Names

- Prefer descriptive names for wide-scope symbols; single-letter names are OK only for tiny local scopes.


## Technical Constraints & Conventions

### Avoid Encodings

- Don't encode types or use prefixes (e.g., `phoneString`, `m_foo`). If needed, encode implementations (e.g., `ShapeFactoryImp`) rather than the interface.

### Avoid Mental Mapping

- Readers should not have to mentally translate your name into the "real" name they know
- **Example:** Do not use single-letter variable names like `r`, `j`, or `k` unless strictly for loop iteration
- Do not use clever or "smart" names that only you understand


## Naming Specific Code Elements

### Class Names

- Use nouns (e.g., `Customer`, `Account`). Avoid vague names like `Manager` or `Data`.

### Method Names

- Use verbs (e.g., `postPayment`, `deletePage`).
- Follow conventions for accessors (`get`/`set`) and use named factory methods instead of ambiguous constructors.

### Don't Be Cute

- Avoid slang, cultural jokes, or colloquialisms
- **Example:** Don't use `whack()` to mean `kill()`, or `eatMyShorts()` to mean `abort()`
- Say what you mean


## Conceptual Consistency

### Pick One Word per Concept

- Use a single term for a concept across the project (don't mix `fetch`/`get`/`retrieve`).

### Don't Pun

- Avoid using the same word for two different purposes
- **Example:** If `add` creates a new value by adding two existing values, do not use `add` for a method that puts a single parameter into a collection
  - Use `insert` or `append` instead


## Contextual Naming

### Use Solution Domain Names

- It is acceptable to use computer science terms, algorithm names, pattern names, and math terms
  - e.g., `AccountVisitor`, `JobQueue`
- Programmers reading your code will understand these technical concepts

### Use Problem Domain Names

- If there is no "programmer" term for what you are doing, use the name from the problem domain (the business side)
- This allows you to ask a domain expert what the name means if the code is unclear

### Add Meaningful Context

- Enclose names in well-named classes, functions, or namespaces to provide context
- **Example:** `firstName`, `lastName`, `street`, `state` are clear when together
  - If `state` is used alone, it might be ambiguous
  - Wrapping them in an `Address` class makes the context clear

### Don't Add Gratuitous Context

- Do not prefix every class in your application with the project acronym
  - e.g., avoid `GSDAccountAddress` in the "Gas Station Deluxe" project
- Shorter names are generally better as long as they are clear