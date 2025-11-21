# Chapter 2 - Meaningful Names

## TL;DR

Choose clear, intention-revealing names that are:
- **Pronounceable and searchable** – avoid single letters and abbreviations
- **Descriptive without noise** – no redundant words or type encodings
- **Consistent** – use one word per concept across your codebase
- **Contextual** – provide clues about purpose, domain, and scope

---

## General Naming Principles

### Use Intention-Revealing Names

Names should answer three big questions:
- Why does it exist?
- What does it do?
- How is it used?

- If a name requires a comment to explain its purpose, the name is not revealing its intent.
- **Example:** Instead of `int d; // elapsed time in days`, use `int elapsedTimeInDays;`

### Avoid Disinformation

- Do not use words that have a specific entrenched meaning if they do not apply
  - e.g., do not use `accountList` unless the container is actually a List
  - Use `accountGroup` or `bunchOfAccounts` instead
- Avoid using names that look too similar to each other
  - e.g., `XYZControllerForEfficientHandlingOfStrings` vs. `XYZControllerForEfficientStorageOfStrings`
- Avoid using lower-case `l` or uppercase `O` as variable names, as they look like the constants `1` and `0`

### Make Meaningful Distinctions

- Avoid "noise words" that add no value
  - If you have a class named `Product`, creating another called `ProductInfo` or `ProductData` provides no distinct meaning
- Number-series naming (e.g., `a1`, `a2`, `a3`) is non-informative
  - Names should provide clues about the author's intention
- Redundant words like `Variable`, `Object`, or `String` in a name (e.g., `nameString`) are unnecessary


## Readability & Communication

### Use Pronounceable Names

- Programming is a social activity; names must be easy to say out loud during discussions
- **Example:** Avoid `genymdhms` (generation year, month, day...); instead use `generationTimestamp`

### Use Searchable Names

- Longer names are better than shorter ones if they are used often or have a large scope
- Single-letter names are hard to search for
  - e.g., searching for `e` or `7` yields too many results
- **Rule of Thumb:** The length of a name should correspond to the size of its scope
  - Single-letter names are only acceptable as local variables inside short methods (like loop counters)


## Technical Constraints & Conventions

### Avoid Encodings

- **Hungarian Notation:** Do not encode types in names
  - e.g., `phoneString`
  - Modern IDEs handle type checking, so this is just noise
- **Member Prefixes:** Do not use prefixes like `m_` for member variables
  - Classes should be small enough that you don't need them
- **Interfaces:** If you must distinguish an interface from its implementation, encode the implementation
  - e.g., `ShapeFactoryImp`
  - Avoid `IShapeFactory`

### Avoid Mental Mapping

- Readers should not have to mentally translate your name into the "real" name they know
- **Example:** Do not use single-letter variable names like `r`, `j`, or `k` unless strictly for loop iteration
- Do not use clever or "smart" names that only you understand


## Naming Specific Code Elements

### Class Names

- Classes and objects should be nouns or noun phrases
  - e.g., `Customer`, `WikiPage`, `Account`
- Avoid generic names like `Manager`, `Processor`, `Data`, or `Info`
- A class name should not be a verb

### Method Names

- Methods should be verbs or verb phrases
  - e.g., `postPayment`, `deletePage`, `save`
- Accessors, mutators, and predicates should be prefixed with `get`, `set`, and `is` (following the JavaBean standard)
- When constructors are overloaded, use static factory methods with names that describe the arguments
  - e.g., `Complex.FromRealNumber(23.0)` is better than `new Complex(23.0)`

### Don't Be Cute

- Avoid slang, cultural jokes, or colloquialisms
- **Example:** Don't use `whack()` to mean `kill()`, or `eatMyShorts()` to mean `abort()`
- Say what you mean


## Conceptual Consistency

### Pick One Word per Concept

- Choose one word for one abstract concept and stick with it across the entire project
- **Example:** Do not use `fetch`, `retrieve`, and `get` interchangeably for the same action in different classes
- Consistent naming helps users learn the API quickly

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