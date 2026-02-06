# Chapter 9: Unit Tests Notes

# TL;DR

- **TDD is not just about writing tests first**—it’s about **designing code through tests**.  
- **Clean tests** are the foundation of maintainable, reliable software.  
- **F.I.R.S.T.** ensures tests are **efficient, isolated, and trustworthy**.  
- **Duplication** is the enemy of clean tests—use patterns like TEMPLATE METHOD to eliminate it.  

## The Three Laws of TDD
- **First Law**: Write a failing unit test **before** writing any production code.  
  → *You may not write production code until you have written a failing unit test.*

- **Second Law**: Write only the **minimum** necessary to make the test fail.  
  → *Not compiling is failing.*  
  → Avoid over-engineering tests; keep them simple and focused.

- **Third Law**: Write only the **minimum** production code needed to pass the current test.  
  → *Avoid writing more code than required to satisfy the test.*

- **Moral**: Test code is **as important as production code**. Both must be clean, maintainable, and well-designed.

---

## What Makes a Clean Test?
- **Readability** is the **core** of clean tests. Prioritize it above all else.  
  → *Readability, readability, and readability.*

- **Eliminate Duplication**:  
  - Use the **TEMPLATE METHOD pattern** to:  
    - Place `given/when` logic in a **base class**.  
    - Use **derivatives** for `then` assertions.  
  - Alternatively, create a **separate test class**:  
    - Use `@Before` for `given/when` setup.  
    - Place `when` logic in each `@Test` method.  

---

## F.I.R.S.T. Principles for Clean Tests
### F: Fast  
- Tests should run **quickly**.  
- Slow tests discourage frequent execution, leading to delayed issue detection and code rot.  

### I: Independent  
- Tests must **not depend on each other**.  
- Run each test **independently** and in **any order**.  
- Avoid cascading failures from dependent tests.  

### R: Repeatable  
- Tests must work in **any environment** (dev, QA, production, or offline).  
- Avoid excuses for test failures due to environmental differences.  

### S: Self-Validating  
- Tests should have a **boolean output** (pass/fail).  
- Avoid manual log file checks or file comparisons.  
- Failures must be **objective**, not subjective.  
