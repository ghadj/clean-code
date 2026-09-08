# Chapter 2 - Meaningful Names

## TL;DR

- Use intention-revealing names that explain purpose and usage.
- Prefer pronounceable, searchable names over single letters.
- Avoid redundant words and type encodings. Stay consistent.

---

## Reveal Intent

- A name should say why it exists, what it does, and how it's used.
- If a name needs a comment, rename it. Prefer `elapsedTimeInDays` to `d`.
- Don't make readers translate. Avoid clever names only you understand.

## Avoid Disinformation and Noise

- Don't call a non-list `accountList`. Avoid `l` and `O`; they look like `1` and `0`.
- Skip noise words. `ProductInfo` adds nothing to `Product`.
- Skip number series (`a1`, `a2`) and type suffixes (`nameString`).

## Make Names Readable

- Use names you can say: `generationTimestamp`, not `genymdhms`.
- Use names you can grep. Single letters belong only in tiny scopes.
- Don't encode type or scope (`phoneString`, `m_foo`). Encode implementations instead (`ShapeFactoryImp`).

## Name Classes and Methods

- Classes are nouns: `Customer`, `Account`. Avoid `Manager` and `Data`.
- Methods are verbs: `postPayment`, `deletePage`. Follow `get`/`set` conventions, and prefer named factory methods to ambiguous constructors.
- Don't be cute. `whack()` is not `kill()`.

## Stay Consistent and Use the Right Vocabulary

- One word per concept. Don't mix `fetch`, `get`, and `retrieve`.
- Don't pun. If `add` combines two values, use `insert` for adding to a collection.
- Solution domain names are fine (`AccountVisitor`, `JobQueue`). Otherwise use problem domain names, so you can ask an expert.
- Add context by grouping. `state` is vague alone, clear inside `Address`. But don't prefix every class with the project acronym.
