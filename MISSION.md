# Mission: Programming from First Principles, the Clean Code Way

## Why
The learner has dabbled in code but nothing stuck. The goal is durable, from-first-principles
programming ability in JavaScript/TypeScript — the kind that *stays* — by learning each core
concept **together with the habit of writing it cleanly**, so good practice is the foundation,
not a retrofit. Robert C. Martin's *Clean Code* is the spine of the course.

## Success looks like
- Reads an unfamiliar piece of JS and can explain what it does and whether it's well-written.
- Writes small programs whose names, functions, and structure another person can follow without help.
- Can take a messy snippet and refactor it — better names, smaller functions, fewer surprises.
- Has internalised the core Clean Code vocabulary and can name *why* a piece of code is clean or not.
- Reaches for tests and error handling as a default, not an afterthought.

## Constraints
- Baseline: has "dabbled" — followed a tutorial or two, a few basics, nothing durable. Start gentle.
- Language: JavaScript, moving into TypeScript as concepts warrant. (Book's examples are Java — we translate.)
- Format: learner works **directly with Claude** — lessons can use live, interactive feedback loops.
- Working memory is small: one tightly-scoped win per lesson.

## Out of scope (for now)
- Framework-specific work (React, Node backends, build tooling).
- Computer-science theory (Big-O, data-structure internals) beyond what a concept needs.
- Concurrency and large-system architecture (late-book chapters) until fundamentals are solid.

## Course arc — 13 lessons across 5 phases (all built; see `index.html`)
**Phase 1 · Code Is for Humans** — L1 Meaningful Names · L2 Values, Variables & Types · L3 Formatting
**Phase 2 · Functions** — L4 Do One Thing · L5 Arguments & Side Effects · L6 Comments
**Phase 3 · Data, Errors & Types** — L7 Objects vs Data Structures · L8 Error Handling · L9 TypeScript
**Phase 4 · Confidence** — L10 Unit Tests & TDD · L11 Classes
**Phase 5 · Putting It Together** — L12 Code Smells & Refactoring · L13 Simple Design (capstone)

Each lesson braids a programming primitive with its clean-code habit, ends with a paste-back task, and is
short enough for working memory. The learner works through them in order with the tutor (Claude).
