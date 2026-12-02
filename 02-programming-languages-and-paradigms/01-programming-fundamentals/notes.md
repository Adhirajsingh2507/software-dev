# 02.01 — Programming Fundamentals

> **Domain:** [02 — Programming Languages and Paradigms](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Explain what each construct does at runtime, not just its syntax.
- Reason about scope, lifetime, and memory.

## Topic map

| Topic | What you must understand |
|---|---|
| **Variables and Data Types** | Binding vs value; primitives vs references; integer overflow; floating-point representation (IEEE 754). |
| **Operators and Expressions** | Precedence, short-circuit evaluation, equality semantics (`==` vs `===`), integer vs float division. |
| **Conditional Statements** | if/switch/pattern matching; exhaustiveness checks (TypeScript `never`). |
| **Loops** | for/while/iterators; off-by-one errors; loop invariants. |
| **Functions** | Parameters (by value vs by reference), return values, recursion, pure vs impure functions. |
| **Modules and Packages** | Encapsulation boundaries; ESM vs CommonJS; Python packages; dependency resolution. |
| **Scope and Closures** | Lexical scope; closures capture variables, not values; the classic loop-closure bug. |
| **Memory Management** | Stack vs heap; manual (C), garbage-collected (JS, Java, Go), ownership (Rust); leaks in GC languages. |

## Practice
- Explain why `0.1 + 0.2 !== 0.3`, then show how to handle money correctly.
- Write a closure-based counter and a version that leaks memory in a long-running Node process.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What does a closure capture: the variable or its value at creation time?
2. Where do primitives and objects live in JavaScript's memory model (conceptually)?
3. Can a garbage-collected program leak memory? How?

## Resources
- *Eloquent JavaScript* (free); *Fluent Python*; MDN docs.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Variables and Data Types** — I can explain it from first principles and apply it.
- [ ] **Operators and Expressions** — I can explain it from first principles and apply it.
- [ ] **Conditional Statements** — I can explain it from first principles and apply it.
- [ ] **Loops** — I can explain it from first principles and apply it.
- [ ] **Functions** — I can explain it from first principles and apply it.
- [ ] **Modules and Packages** — I can explain it from first principles and apply it.
- [ ] **Scope and Closures** — I can explain it from first principles and apply it.
- [ ] **Memory Management** — I can explain it from first principles and apply it.
