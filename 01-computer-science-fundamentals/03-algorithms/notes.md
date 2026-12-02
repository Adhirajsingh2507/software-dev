# 01.03 — Algorithms

> **Domain:** [01 — Computer Science Fundamentals](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Recognise problem patterns and map them to algorithm families.
- Prove correctness informally (invariants, exchange arguments).
- Implement the classic algorithms without references.

## Topic map

| Topic | What you must understand |
|---|---|
| **Searching and Sorting** | Binary search (and on answer space), merge/quick/heap sort, counting/radix sort, stability, O(n log n) comparison lower bound. |
| **Recursion and Backtracking** | Base case + reduction; state-space search with pruning (N-Queens, subsets, permutations, Sudoku). |
| **Divide and Conquer** | Split, solve, combine; the Master theorem; merge sort, quickselect, closest pair. |
| **Greedy Algorithms** | Locally optimal choices; prove with exchange arguments; interval scheduling, Huffman coding, MST. |
| **Dynamic Programming** | Overlapping subproblems + optimal substructure; memoisation vs tabulation; knapsack, LCS, edit distance, state design. |
| **Graph Algorithms** | BFS, DFS, topological sort, cycle detection, connected/strongly connected components, MST (Kruskal, Prim). |
| **Shortest Path Algorithms** | BFS (unweighted), Dijkstra (non-negative), Bellman-Ford (negative edges — the basis of distance-vector routing), Floyd-Warshall, A*. |
| **String Algorithms** | Two pointers, sliding window, KMP, Rabin-Karp, Z-algorithm, suffix arrays (awareness). |
| **Computational Complexity** | P, NP, NP-complete, NP-hard; reductions; why some problems need heuristics or approximation. |

## Practice
- Solve 5 problems per family: binary search, sliding window, backtracking, DP, graphs.
- Implement Dijkstra with a heap, then explain why it fails with negative edges.
- Write top-down and bottom-up DP for edit distance and compare memory usage.

## Interview questions
- Find the k-th largest element — compare sorting, a heap, and quickselect.
- Given task dependencies, produce a valid execution order or report a cycle.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why does Dijkstra's greedy choice work only for non-negative weights?
2. What two properties must a problem have for DP to apply?
3. OSPF uses which shortest-path algorithm? Distance-vector protocols like RIP use which?

## Resources
- CLRS; Skiena — *The Algorithm Design Manual* (the "war stories" are excellent).
- Kleinberg & Tardos — *Algorithm Design*.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Searching and Sorting** — I can explain it from first principles and apply it.
- [ ] **Recursion and Backtracking** — I can explain it from first principles and apply it.
- [ ] **Divide and Conquer** — I can explain it from first principles and apply it.
- [ ] **Greedy Algorithms** — I can explain it from first principles and apply it.
- [ ] **Dynamic Programming** — I can explain it from first principles and apply it.
- [ ] **Graph Algorithms** — I can explain it from first principles and apply it.
- [ ] **Shortest Path Algorithms** — I can explain it from first principles and apply it.
- [ ] **String Algorithms** — I can explain it from first principles and apply it.
- [ ] **Computational Complexity** — I can explain it from first principles and apply it.
