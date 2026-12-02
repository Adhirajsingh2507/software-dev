# 01.04 — Algorithm Analysis

> **Domain:** [01 — Computer Science Fundamentals](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Derive time and space complexity of any code you write.
- Use amortised analysis correctly.
- Argue trade-offs between time, memory, and simplicity.

## Topic map

| Topic | What you must understand |
|---|---|
| **Big O, Omega and Theta** | Upper, lower, and tight asymptotic bounds; dropping constants; best, worst, and average case are separate from O/Ω/Θ. |
| **Time Complexity** | Counting operations; nested loops; recursion trees; logarithms from halving. |
| **Space Complexity** | Auxiliary vs input space; the recursion stack; in-place algorithms. |
| **Amortized Analysis** | Aggregate, accounting, and potential methods; dynamic array doubling; union-find. |
| **Trade-off Analysis** | Time vs space (caching, precomputation), simplicity vs speed, constants and cache effects that Big O hides. |

## Practice
- Derive complexity for 10 snippets of your own code (TypeScript and Python).
- Prove that dynamic-array append is amortised O(1) using the accounting method.

## Interview questions
- Your O(n log n) solution is slower than an O(n²) one for n = 50. Why can that happen?

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What is the complexity of `for i in 1..n: for j in i..n`?
2. Why is recursive Fibonacci exponential but memoised Fibonacci linear?
3. What does "amortised O(1)" promise, and what does it not promise?

## Resources
- CLRS chapters 3 and 17.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Big O, Omega and Theta** — I can explain it from first principles and apply it.
- [ ] **Time Complexity** — I can explain it from first principles and apply it.
- [ ] **Space Complexity** — I can explain it from first principles and apply it.
- [ ] **Amortized Analysis** — I can explain it from first principles and apply it.
- [ ] **Trade-off Analysis** — I can explain it from first principles and apply it.
