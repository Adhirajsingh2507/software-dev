# 05.03 — System Programming

> **Domain:** [05 — Operating Systems and System Programming](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Write small programs directly against the OS API.
- Understand what Node.js and Python do on your behalf.

## Topic map

| Topic | What you must understand |
|---|---|
| **File Descriptors** | Everything is a file; stdin/stdout/stderr; `dup2`; `ulimit -n`; descriptor leaks. |
| **Sockets** | `socket`/`bind`/`listen`/`accept`/`connect`; TCP vs UDP; non-blocking I/O; `epoll` (what libuv uses). |
| **Processes and Threads** | `fork`/`exec` vs `posix_spawn`; pthreads; worker threads in Node. |
| **Signals** | Handlers, async-signal safety, signal masks; SIGTERM handling for graceful shutdown. |
| **Synchronization** | Mutexes, condition variables, semaphores, atomics, memory ordering (awareness). |
| **Memory Allocation** | `malloc`/`free`, `brk`/`mmap`, fragmentation, allocators (jemalloc), Valgrind and ASan. |

## Practice
- Write a TCP echo server in C using `epoll`, then compare it with the same server in Node.
- Write a C program with a use-after-free, catch it with AddressSanitizer, and fix it.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What is `epoll`, and why does it scale better than one thread per connection?
2. Why must signal handlers only call async-signal-safe functions?
3. What happens when a process hits its file-descriptor limit?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **File Descriptors** — I can explain it from first principles and apply it.
- [ ] **Sockets** — I can explain it from first principles and apply it.
- [ ] **Processes and Threads** — I can explain it from first principles and apply it.
- [ ] **Signals** — I can explain it from first principles and apply it.
- [ ] **Synchronization** — I can explain it from first principles and apply it.
- [ ] **Memory Allocation** — I can explain it from first principles and apply it.
