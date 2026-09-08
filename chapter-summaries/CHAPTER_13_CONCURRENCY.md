# Chapter 13 - Concurrency

## TL;DR

- Concurrency decouples *what* gets done from *when* it gets done.
- It isn't free: overhead, complexity, and bugs that don't reproduce.
- Keep concurrency code separate, limit shared data, and keep threads independent.
- Threaded code needs its own testing discipline.

---

## Why, and What's Actually True

- Decoupling *what* from *when* improves throughput and structure. Sometimes it's about response time instead: many users, each expecting a timely answer.
- It does **not** always improve performance. Only when there's real wait time to share.
- It **does** change your design, and using a container doesn't excuse you from understanding it.
- Correct concurrency is complex even for simple problems, and the bugs aren't repeatable — so they get dismissed as one-offs.

## Defense Principles

- **Single Responsibility.** Concurrency code has its own lifecycle and its own difficulties. Keep it out of application logic.
- **Limit the scope of data.** Every place shared data can be modified is a chance to forget a lock. Encapsulate severely.
- **Use copies.** Copy objects, work on the copies, merge in one thread. Cheaper than getting locking right.
- **Keep threads independent.** Each thread handles one request from unshared sources, in local variables. Then there's nothing to synchronize.

## Know Your Library and the Models

- Use thread-safe collections like `ConcurrentHashMap`. They beat a synchronized wrapper.
- Use the executor framework for unrelated tasks instead of managing threads yourself. Prefer nonblocking solutions.
- Learn the classic models: producer-consumer, readers-writers, dining philosophers. Most situations are a variation of one.
- Learn the vocabulary precisely: bound resources, mutual exclusion, starvation, deadlock, livelock.
- Keep synchronized sections few and small, but exactly as large as they need to be. Get shutdown code right early; it's harder than it looks.

## Testing Threaded Code

- Treat every spurious failure as a real threading bug. There are no one-offs.
- Get the non-threaded code working first. Don't debug both at once.
- Make threaded code pluggable and tunable: vary thread counts, swap in test doubles.
- Run with more threads than processors, and on every target platform.
- Instrument the code to force failures, with `sleep`/`yield` calls or an automated jiggling tool. Automated is better.
