# 01.02 — Data Structures

> **Domain:** [01 — Computer Science Fundamentals](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Choose the right structure for an access pattern and justify it with complexity.
- Implement each core structure from scratch at least once.
- Recognise which structure a library or database uses internally.

## Topic map

| Topic | What you must understand |
|---|---|
| **Arrays and Matrices** | Contiguous memory, O(1) index, cache locality, dynamic arrays (amortised O(1) append), 2D layout (row-major). |
| **Linked Lists** | Pointer-based, O(1) insert/delete at a known node, O(n) search, poor cache locality; singly, doubly, circular. |
| **Stacks and Queues** | LIFO/FIFO, deques, circular buffers; call stack, undo, BFS, job queues. |
| **Hash Tables** | Hash functions, collisions (chaining, open addressing), load factor, resizing, average O(1) vs worst O(n), hash-flooding attacks. |
| **Trees and Binary Trees** | Terminology, traversals (pre/in/post/level order), height, recursion on trees. |
| **BST, AVL and Red-Black Trees** | BST ordering invariant; balancing via rotations keeps O(log n); red-black trees back many language maps. |
| **Heaps and Priority Queues** | Array-backed complete binary tree, O(log n) push/pop, O(n) heapify; schedulers, Dijkstra, top-k. |
| **Graphs** | Adjacency list vs matrix; trade-offs for sparse vs dense graphs. |
| **Tries** | Prefix trees for autocomplete, IP routing (longest-prefix match), dictionary lookups. |
| **Disjoint Set Union** | Union-find with path compression + union by rank (≈ O(1) amortised); Kruskal's algorithm, connectivity. |

## Practice
- Implement a hash map with chaining and resizing; measure behaviour as the load factor rises.
- Implement a min-heap and use it for top-k most frequent words.
- Build a trie-based autocomplete for 100k words.

## Interview questions
- Design an LRU cache with O(1) get and put.
- When would you choose a balanced BST over a hash table?

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why is iterating an array faster than a linked list even though both are O(n)?
2. What happens to a hash table's performance as the load factor approaches 1 with open addressing?
3. Which structure gives O(log n) insert and O(1) access to the minimum?

## Resources
- *Introduction to Algorithms* (CLRS) — parts III and V.
- *Algorithms* — Sedgewick & Wayne (+ free Princeton Coursera course).
- NeetCode / LeetCode patterns, practised by data structure.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Arrays and Matrices** — I can explain it from first principles and apply it.
- [ ] **Linked Lists** — I can explain it from first principles and apply it.
- [ ] **Stacks and Queues** — I can explain it from first principles and apply it.
- [ ] **Hash Tables** — I can explain it from first principles and apply it.
- [ ] **Trees and Binary Trees** — I can explain it from first principles and apply it.
- [ ] **BST, AVL and Red-Black Trees** — I can explain it from first principles and apply it.
- [ ] **Heaps and Priority Queues** — I can explain it from first principles and apply it.
- [ ] **Graphs** — I can explain it from first principles and apply it.
- [ ] **Tries** — I can explain it from first principles and apply it.
- [ ] **Disjoint Set Union** — I can explain it from first principles and apply it.
