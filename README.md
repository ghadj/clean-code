# Clean Code Notes

Chapter-by-chapter study notes on Robert C. Martin's *Clean Code*, with a short critical review.

**Practice** · 2025–2026 · Markdown · All rights reserved

Read online: [ghadj.github.io/clean-code](https://ghadj.github.io/clean-code/)

## Overview

Notes on *Clean Code: A Handbook of Agile Software Craftsmanship* by Robert C. Martin, one page per chapter. Each page opens with a TL;DR and then summarises the chapter's advice in short, paraphrased bullets. Chapter 17 condenses the book's closing catalogue of 66 smells and heuristics into a review checklist.

These are personal study notes and interpretations. They supplement the book; they do not replace it. Read the book for the full context and examples.

## Chapters

| Chapter | Topic | Description |
|---------|-------|-------------|
| 01 | Clean Code | Introduction; no summary, just sets up why the book exists. |
| 02 | [Meaningful Names](./chapter-summaries/CHAPTER_02_MEANINGFUL_NAMES.md) | Choosing clear, intention-revealing names. |
| 03 | [Functions](./chapter-summaries/CHAPTER_03_FUNCTIONS.md) | Writing small, focused, well-named functions. |
| 04 | [Comments](./chapter-summaries/CHAPTER_04_COMMENTS.md) | When a comment earns its place, and better alternatives. |
| 05 | [Formatting](./chapter-summaries/CHAPTER_05_FORMATTING.md) | Vertical/horizontal layout and team conventions. |
| 06 | [Objects and Data Structures](./chapter-summaries/CHAPTER_06_OBJECTS_DATA_STRUCTURES.md) | Objects vs. data structures, and the Law of Demeter. |
| 07 | [Error Handling](./chapter-summaries/CHAPTER_07_ERROR_HANDLING.md) | Exceptions over error codes; keeping logic clean. |
| 08 | [Boundaries](./chapter-summaries/CHAPTER_08_BOUNDARIES.md) | Wrapping third-party code; learning tests. |
| 09 | [Unit Tests](./chapter-summaries/CHAPTER_09_UNIT_TESTS.md) | TDD's three laws, clean tests, F.I.R.S.T. |
| 10 | [Classes](./chapter-summaries/CHAPTER_10_CLASSES.md) | Small, cohesive classes with one responsibility. |
| 11 | [Systems](./chapter-summaries/CHAPTER_11_SYSTEMS.md) | Separating construction from use; growing systems incrementally. |
| 12 | [Emergence](./chapter-summaries/CHAPTER_12_EMERGENCE.md) | Kent Beck's four rules of simple design. |
| 13 | [Concurrency](./chapter-summaries/CHAPTER_13_CONCURRENCY.md) | Defense principles, execution models, testing threaded code. |
| 14 | [Successive Refinement](./chapter-summaries/CHAPTER_14_SUCCESSIVE_REFINEMENT.md) | The `Args` parser, refined step by step. |
| 15 | [JUnit Internals](./chapter-summaries/CHAPTER_15_JUNIT_INTERNALS.md) | Improving `ComparisonCompactor`; the Boy Scout Rule. |
| 16 | [Refactoring SerialDate](./chapter-summaries/CHAPTER_16_REFACTORING_SERIALDATE.md) | Making `SerialDate` testable, then refactoring it. |
| 17 | [Smells and Heuristics](./chapter-summaries/CHAPTER_17_SMELLS_AND_HEURISTICS.md) | Full 66-item catalog, grouped by category. |

## Impressions

The book undeniably covers clean code principles that are well established, and the early chapters
deliver them well; names, functions, comments, and formatting are concrete, and the advice is easy
to apply the next day.

The later chapters are weaker. Some of them, (systems, concurrency and emergence) are each a whole
book on their own, and a single chapter can only skim them. What is left is mostly theory, which is
an odd fit for a book that is otherwise practical and technical. Without enough depth or worked
examples, those topics are hard to appreciate and offer little you can act on.

## Repository structure

```
README.md            index, impressions and notice (also the site's home page)
chapter-summaries/   one page per chapter, 02 to 17
_config.yml          GitHub Pages settings
```

## Context

Written in 2025–2026 as personal study notes.

## References

1. R. C. Martin. *Clean Code: A Handbook of Agile Software Craftsmanship*.

## License

No license: all rights reserved. *Clean Code* is © Robert C. Martin; these notes paraphrase it and contain no code or passages from the book.
