# 02.05 — Advanced Language Concepts

> **Domain:** [02 — Programming Languages and Paradigms](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Use type systems to make illegal states unrepresentable.
- Explain how async and GC work under the hood in your languages.

## Topic map

| Topic | What you must understand |
|---|---|
| **Generics** | Parametric polymorphism; constraints (`T extends`); variance (co-/contra-variance). |
| **Type Systems** | Soundness, structural vs nominal, algebraic data types (discriminated unions). |
| **Static vs Dynamic Typing** | Types checked at compile time vs runtime; trade-offs for safety, speed, and flexibility. |
| **Strong vs Weak Typing** | How much implicit coercion the language allows (JS `"1" + 1`). |
| **Type Inference** | The compiler deduces types (Hindley-Milner in ML/Haskell; local inference in TS and Rust). |
| **Reflection** | Inspecting types and objects at runtime; decorators and metadata (NestJS DI). |
| **Metaprogramming** | Code that writes or modifies code: macros, decorators, proxies, codegen. |
| **Asynchronous Programming** | Callbacks → promises → async/await; event loop phases; microtasks vs macrotasks; cancellation (AbortSignal). |
| **Memory and Garbage Collection** | Mark-and-sweep, generational GC (V8 young/old generation), stop-the-world pauses, reference counting (Python), ownership (Rust). |

## Practice
- Model an order lifecycle as a discriminated union so invalid transitions don't compile.
- Predict the output order of a mix of `setTimeout`, `Promise.then`, and `queueMicrotask`, then verify.

## Interview questions
- Explain the Node.js event loop and microtask queue.
- How does generational GC exploit the fact that most objects die young?

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Is TypeScript's type system sound? Give one escape hatch.
2. What runs first: a resolved promise's `.then` or a `setTimeout(fn, 0)`?
3. Why can a long GC pause hurt p99 latency?

## Resources
- *Effective TypeScript* — Dan Vanderkam; the Node.js docs page on the event loop.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Generics** — I can explain it from first principles and apply it.
- [ ] **Type Systems** — I can explain it from first principles and apply it.
- [ ] **Static vs Dynamic Typing** — I can explain it from first principles and apply it.
- [ ] **Strong vs Weak Typing** — I can explain it from first principles and apply it.
- [ ] **Type Inference** — I can explain it from first principles and apply it.
- [ ] **Reflection** — I can explain it from first principles and apply it.
- [ ] **Metaprogramming** — I can explain it from first principles and apply it.
- [ ] **Asynchronous Programming** — I can explain it from first principles and apply it.
- [ ] **Memory and Garbage Collection** — I can explain it from first principles and apply it.
