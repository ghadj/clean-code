# Chapter 16 - Refactoring SerialDate

## TL;DR

- An extended worked example: refactoring `SerialDate` from the JCommon library.
- Make it testable first. Everything else depends on that.
- Then refactor in small steps, fixing the bugs the tests expose.
- The real point is the closing one: we all review each other's code, and we owe it honest improvement.

---

## Make It Testable First

- Write tests before changing anything. You can't refactor what you can't verify.
- Use a coverage tool to find the paths the tests never reach. That's where refactoring is dangerous.
- Several new tests fail immediately, revealing bugs already shipped in the library.

## The Key Refactorings

- **Rename for intent.** `SerialDate` names an implementation detail. The concept is a date, so it becomes `DayDate`.
- **Replace int constants with enums.** `static final int` months and days offered no type safety. `Month` and `Day` enums make the misuse impossible and delete a pile of validation code.
- **Delete dead code and fix the comments.** Remove unused methods, obsolete headers, and comments that restate or contradict the code.
- **Fix the hierarchy and apply SRP.** Move misplaced responsibilities between the base class and `SpreadsheetDate`, and extract calendar helpers into `DateUtil`.

## The Lesson

- Small steps, tests green throughout. No single change is dramatic; the total is.
- Professional review is a duty, not an attack. The right response to improvable code is to improve it — and to accept the same on your own.
