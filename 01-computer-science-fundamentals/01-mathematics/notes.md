# 01.01 — Mathematics

> **Domain:** [01 — Computer Science Fundamentals](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Read and write proofs (induction, contradiction) about programs.
- Use linear algebra, calculus, and probability as tools for ML and performance reasoning.
- Model problems as sets, logic, and graphs.

## Topic map

| Topic | What you must understand |
|---|---|
| **Discrete Mathematics** | Logic, proofs (direct, contradiction, induction), counting, permutations/combinations, pigeonhole principle, recurrences. |
| **Linear Algebra** | Vectors, matrices, dot products, matrix multiplication as transformation, rank, eigenvalues/eigenvectors, SVD — the backbone of ML. |
| **Calculus** | Limits, derivatives (rate of change), chain rule (→ backpropagation), partial derivatives, gradients, integrals as accumulation. |
| **Probability and Statistics** | Random variables, distributions, expectation/variance, Bayes' theorem, conditional independence, sampling, confidence intervals, hypothesis tests. |
| **Set Theory** | Sets, relations, functions, cardinality; maps directly to SQL (union, intersection, joins) and type systems. |
| **Boolean Algebra** | AND/OR/NOT/XOR, De Morgan's laws, truth tables, simplification — conditions in code and logic gates in hardware. |
| **Graph Theory** | Vertices/edges, directed/undirected, weighted, paths, cycles, trees, connectivity, bipartite graphs — networks, dependencies, social graphs. |

## Practice
- Prove by induction that a recursive sum function is correct.
- Implement matrix multiplication from scratch, then compare its speed with NumPy and explain the gap.
- Compute P(disease | positive test) with Bayes for a 1%-prevalence, 95%-accurate test.

## Interview questions
- Why does the chain rule make backpropagation possible?
- How would you detect a cycle in a dependency graph?

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Use De Morgan to simplify `!(a && !b)`.
2. How many distinct 4-character PINs use digits 0–9 with no repeated digit?
3. What does an eigenvector of a matrix represent geometrically?

## Resources
- *Mathematics for Computer Science* — Lehman, Leighton, Meyer (MIT, free).
- 3Blue1Brown — *Essence of Linear Algebra* and *Essence of Calculus*.
- *Mathematics for Machine Learning* — Deisenroth, Faisal, Ong (free PDF).

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Discrete Mathematics** — I can explain it from first principles and apply it.
- [ ] **Linear Algebra** — I can explain it from first principles and apply it.
- [ ] **Calculus** — I can explain it from first principles and apply it.
- [ ] **Probability and Statistics** — I can explain it from first principles and apply it.
- [ ] **Set Theory** — I can explain it from first principles and apply it.
- [ ] **Boolean Algebra** — I can explain it from first principles and apply it.
- [ ] **Graph Theory** — I can explain it from first principles and apply it.
