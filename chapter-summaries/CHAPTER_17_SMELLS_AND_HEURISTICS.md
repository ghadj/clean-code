# Chapter 17 - Smells and Heuristics

## TL;DR

- The book's closing catalog: 66 named smells and heuristics with short IDs.
- Use it as a review checklist, not a read-through.
- These are symptoms and cues, not rules. They describe a value system.
- Clusters expand on earlier chapters: Names on 2, Functions on 3, Comments on 4, Tests on 9.

---

## Comments

- **C1 Inappropriate Information** — belongs in version control or the issue tracker, not the source.
- **C2 Obsolete Comment** — it has aged past accuracy. Update it or delete it.
- **C3 Redundant Comment** — says nothing the code doesn't. `i++; // increment i`.
- **C4 Poorly Written Comment** — if it's worth writing, write it well. Brief, correct, no rambling.
- **C5 Commented-Out Code** — delete it. Nobody dares remove it later, so it rots in place.

## Environment

- **E1 Build Requires More Than One Step** — check out, then build with one command. No hunting for jars.
- **E2 Tests Require More Than One Step** — one command or one button. Anything harder and they won't run.

## Functions

- **F1 Too Many Arguments** — zero is best, then one, then two. Three needs justification.
- **F2 Output Arguments** — readers expect arguments in and return values out. Change the owning object's state instead.
- **F3 Flag Arguments** — a boolean argument announces the function does two things. Split it.
- **F4 Dead Function** — nobody calls it. Delete it.

## General

- **G1 Multiple Languages in One Source File** — minimize the number and extent of extra languages per file.
- **G2 Obvious Behavior Is Unimplemented** — the Principle of Least Surprise. Missing obvious behavior makes readers distrust every other name.
- **G3 Incorrect Behavior at the Boundaries** — don't trust your intuition at the edges. Prove every boundary with a test.
- **G4 Overridden Safeties** — disabling failing tests or ignoring warnings. Chernobyl happened this way.
- **G5 Duplication** — the most important rule here. Every duplicate is a missed abstraction.
- **G6 Code at Wrong Level of Abstraction** — separate concepts by level and keep them separated.
- **G7 Base Classes Depending on Their Derivatives** — the base should know nothing of its subclasses, so both can deploy independently.
- **G8 Too Much Information** — a good module has a small interface. Hide data, helpers, constants, temporaries.
- **G9 Dead Code** — unreachable branches and impossible cases. Delete them before they drift.
- **G10 Vertical Separation** — declare variables just above their use, helpers just below their caller.
- **G11 Inconsistency** — do similar things the same way, so readers learn once.
- **G12 Clutter** — empty constructors, unused variables, meaningless comments. Clear them out.
- **G13 Artificial Coupling** — don't couple things that don't depend on each other.
- **G14 Feature Envy** — a method more interested in another class's data than its own. Move it there.
- **G15 Selector Arguments** — any argument that just picks a behavior. Prefer several small functions.
- **G16 Obscured Intent** — dense, "clever" code. Run-on expressions and magic numbers hide meaning.
- **G17 Misplaced Responsibility** — put code where a reader expects it, not where it was easy to write.
- **G18 Inappropriate Static** — `static` forecloses polymorphism. If behavior might vary by type, make it an instance method.
- **G19 Use Explanatory Variables** — name the intermediate values of a long computation.
- **G20 Function Names Should Say What They Do** — if you must read the body to know, the name failed.
- **G21 Understand the Algorithm** — know why it works. Don't shuffle code until the tests pass.
- **G22 Make Logical Dependencies Physical** — ask the other module for the value instead of assuming it.
- **G23 Prefer Polymorphism to If/Else or Switch/Case** — consider polymorphism first. Allow one switch per type of selection.
- **G24 Follow Standard Conventions** — the standard lives in the code, not in a wiki. Everyone follows it.
- **G25 Replace Magic Numbers with Named Constants** — `86400` should be `SECONDS_PER_DAY`. Applies to any literal with hidden meaning.
- **G26 Be Precise** — no floating point for money, no skipped null checks. Ambiguity is a bug in waiting.
- **G27 Structure over Convention** — enforce decisions with structure. An abstract method compels; a naming convention only suggests.
- **G28 Encapsulate Conditionals** — `if (shouldBeDeleted(timer))` beats the raw boolean expression.
- **G29 Avoid Negative Conditionals** — positives read faster than negatives.
- **G30 Functions Should Do One Thing** — a function with sections is several functions sharing a name.
- **G31 Hidden Temporal Couplings** — make required ordering structural. Pass each step's result into the next.
- **G32 Don't Be Arbitrary** — have a reason for your structure. Arbitrary structure invites arbitrary change.
- **G33 Encapsulate Boundary Conditions** — put `level + 1` in a `nextLevel` variable and use that everywhere.
- **G34 Functions Should Descend Only One Level of Abstraction** — the most common violation on this list, and the hardest to fix.
- **G35 Keep Configurable Data at High Levels** — pass constants down. Don't bury them where nobody can find them.
- **G36 Avoid Transitive Navigation** — the Law of Demeter. Talk only to your immediate collaborators.

## Java

- **J1 Avoid Long Import Lists by Using Wildcards** — two or more classes from a package justifies `import package.*`.
- **J2 Don't Inherit Constants** — the reader can't tell where they came from. Use a static import.
- **J3 Constants versus Enums** — enums carry methods, fields, and type safety. `public static final int` carries none.

## Names

- **N1 Choose Descriptive Names** — names are 90% of readability. Change them when better ones appear.
- **N2 Choose Names at the Appropriate Level of Abstraction** — name for meaning, not implementation. `dial` outlives `getPhoneLine`.
- **N3 Use Standard Nomenclature Where Possible** — pattern names and project vocabulary give readers a head start.
- **N4 Unambiguous Names** — long and unambiguous beats short and guessable.
- **N5 Use Long Names for Long Scopes** — `i` is fine in a short loop, terrible as a field.
- **N6 Avoid Encodings** — no Hungarian notation, no `m_` prefixes. They just add a decoding step.
- **N7 Names Should Describe Side-Effects** — a `getOos()` that creates the stream is really `createOrReturnOos()`.

## Tests

- **T1 Insufficient Tests** — test everything that could possibly break.
- **T2 Use a Coverage Tool!** — it shows the gaps in your strategy. Most IDEs display it visually.
- **T3 Don't Skip Trivial Tests** — cheap to write, and their documentary value exceeds the cost.
- **T4 An Ignored Test Is a Question about an Ambiguity** — a legitimate way to record uncertainty about a requirement.
- **T5 Test Boundary Conditions** — the middle is usually right. Bugs live at the edges.
- **T6 Exhaustively Test Near Bugs** — bugs cluster. Find one, test that function hard.
- **T7 Patterns of Failure Are Revealing** — which tests fail often points at the cause faster than reading code.
- **T8 Test Coverage Patterns Can Be Revealing** — what the passing tests cover hints at why the others fail.
- **T9 Tests Should Be Fast** — a slow test gets skipped, and a skipped test protects nothing.

## Conclusion

- The list isn't the point. It describes a value system — a sense of what clean means.
- Knowing the rules isn't enough. They name the destination; craftsmanship is caring enough to head there.
