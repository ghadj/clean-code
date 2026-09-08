# Chapter 14 - Successive Refinement

## TL;DR

- A case study: the `Args` command-line parser, shown as a mess and then cleaned up.
- To write clean code, first write dirty code and then clean it.
- It isn't enough for code to work. Working code left dirty is how legacy systems start.
- Small continuous refinements beat a big rewrite.

---

## The Case Study

- `Args` takes a format string like `"l,p#,d*"` plus an argument array, and exposes the parsed values by type.
- The first draft worked. Adding a second argument type made it smell; a third made it obviously bad.
- The mess was ordinary: type-specific maps, a growing `switch`, parsing and error state tangled together.
- The clean version introduces `ArgumentMarshaler` — one per type, each owning its own parsing and its own value.

## How the Refactoring Went

- One small change at a time, with the full test suite green after each.
- Introduce the marshaler alongside the old code, move one type into it, delete the dead branch, repeat.
- Intermediate states were often *worse*, with two mechanisms coexisting. That's normal. The payoff comes at the end.
- Error handling was pulled out into `ArgsException` instead of flags threaded through the parser.

## Lessons

- **Working isn't done.** Code that works is where the job starts.
- **Rot begins small.** Nobody sets out to write a mess. It accretes one shortcut at a time.
- **Refactor continuously.** The urge to rewrite usually means you deferred the small cleanups too long. Rewrites are expensive and tend to reproduce the mess.
- **Tests make it safe.** Without a suite proving each step, successive refinement is just successive breakage.
- Programming is a craft. You get it working, then you shape it. The shaping is what produces clean code.
