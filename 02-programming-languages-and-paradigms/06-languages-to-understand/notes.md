# 02.06 — Languages to Understand

> **Domain:** [02 — Programming Languages and Paradigms](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Know each language's design goals, strengths, and typical uses.
- Be productive in TS, Python, SQL, and Bash; read Java, Go, C, and Rust.

## Topic map

| Topic | What you must understand |
|---|---|
| **Java** | JVM, strong static typing, mature enterprise ecosystem (Spring), JIT, GC tuning. |
| **JavaScript and TypeScript** | The browser and Node runtime; TypeScript adds static types; your primary backend stack. |
| **Python** | Readability, a huge ML/data ecosystem, the GIL (and free-threaded builds), FastAPI. |
| **C and C++** | Manual memory, pointers, undefined behaviour, systems and performance work; C is how the OS talks. |
| **Go** | Simple language, goroutines and channels, fast compile; widely used for cloud tooling (Kubernetes, Docker, Terraform). |
| **Rust** | Ownership and borrowing give memory safety without GC; fearless concurrency; increasingly used in infrastructure. |
| **SQL** | A declarative language over relations; the most durable skill in this list (see domain 09). |
| **Bash / Shell** | Automation glue, pipes, exit codes, quoting pitfalls, `set -euo pipefail`; ties into your Bash Scripting folder. |

## Practice
- Write the same small HTTP service (health check + one JSON endpoint) in TS, Go, and Python; compare.
- Write one Rust program that fails to compile because of the borrow checker, then fix it and explain why.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why is Go popular for cloud infrastructure tools?
2. What class of bugs does Rust's ownership model eliminate?
3. What does `set -euo pipefail` do in Bash?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Java** — I can explain it from first principles and apply it.
- [ ] **JavaScript and TypeScript** — I can explain it from first principles and apply it.
- [ ] **Python** — I can explain it from first principles and apply it.
- [ ] **C and C++** — I can explain it from first principles and apply it.
- [ ] **Go** — I can explain it from first principles and apply it.
- [ ] **Rust** — I can explain it from first principles and apply it.
- [ ] **SQL** — I can explain it from first principles and apply it.
- [ ] **Bash / Shell** — I can explain it from first principles and apply it.
