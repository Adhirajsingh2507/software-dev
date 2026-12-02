# 01.05 — Computer Science Theory

> **Domain:** [01 — Computer Science Fundamentals](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Explain what computers can and cannot compute.
- Understand how source code becomes running instructions.
- Connect hardware behaviour (caches, pipelines) to software performance.

## Topic map

| Topic | What you must understand |
|---|---|
| **Automata Theory** | DFA/NFA, regular languages, pushdown automata, Turing machines, the halting problem. |
| **Formal Languages** | The Chomsky hierarchy, regular expressions vs context-free grammars, why regex can't parse HTML. |
| **Compiler Theory** | Lexing, parsing (AST), semantic analysis, IR, optimisation, code generation; interpreters vs JIT (V8). |
| **Operating System Concepts** | The kernel's role, processes, memory, I/O, file systems (deep dive in domain 05). |
| **Computer Architecture** | CPU, registers, instruction pipeline, caches (L1/L2/L3), memory hierarchy, branch prediction, SIMD, multicore and cache coherence. |

## Practice
- Write a lexer and recursive-descent parser for arithmetic expressions.
- Benchmark row-major vs column-major traversal of a large 2D array and explain the result with caches.

## Interview questions
- Why is a regex-based HTML parser a bad idea?
- What is a cache miss, and how does data layout affect performance?

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Which automaton recognises balanced parentheses — a DFA or a pushdown automaton? Why?
2. Name the phases a compiler goes through from source to machine code.
3. Why is sequential memory access faster than random access?

## Resources
- Sipser — *Introduction to the Theory of Computation*.
- Nystrom — *Crafting Interpreters* (free online).
- Bryant & O'Hallaron — *Computer Systems: A Programmer's Perspective* (CS:APP).

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Automata Theory** — I can explain it from first principles and apply it.
- [ ] **Formal Languages** — I can explain it from first principles and apply it.
- [ ] **Compiler Theory** — I can explain it from first principles and apply it.
- [ ] **Operating System Concepts** — I can explain it from first principles and apply it.
- [ ] **Computer Architecture** — I can explain it from first principles and apply it.
