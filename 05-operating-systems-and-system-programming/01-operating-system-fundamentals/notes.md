# 05.01 — Operating System Fundamentals

> **Domain:** [05 — Operating Systems and System Programming](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T08 — Concurrency & race conditions (deadlocks, locking)](../../09-database-engineering/deep-dives/T08-concurrency-and-race-conditions.md)

## Learning objectives
- Explain what the kernel does for a process from `fork` to exit.
- Reason about memory, scheduling, and I/O when diagnosing performance.

## Topic map

| Topic | What you must understand |
|---|---|
| **Kernel and User Space** | Privilege rings; why user code can't touch hardware directly; the mode-switch cost. |
| **System Calls** | The user→kernel interface (`read`, `write`, `open`, `mmap`, `clone`); inspect them with `strace`. |
| **Processes** | PID, address space, `fork`/`exec`/`wait`, zombies and orphans, process states. |
| **Threads** | Shared address space; kernel vs user threads; Node's libuv thread pool. |
| **Scheduling** | CFS/EEVDF on Linux, priorities and nice values, time slices, CPU affinity. |
| **Context Switching** | Saving/restoring registers and TLB effects; why too many threads hurt. |
| **Inter-Process Communication** | Pipes, FIFOs, Unix sockets, shared memory, message queues, signals. |
| **Virtual Memory** | Per-process address spaces, page tables, the TLB, overcommit, the OOM killer. |
| **Paging and Segmentation** | Pages and frames, page faults (minor/major), swapping, huge pages. |
| **Deadlocks** | The four Coffman conditions; prevention via lock ordering; detection. |
| **File Systems** | Inodes, directories, links (hard vs soft), journaling (ext4), the page cache, `fsync`. |

## Practice
- `strace -f` a `node` HTTP server handling one request; label every syscall.
- Create a zombie process on purpose, observe it in `ps`, then reap it.
- Trigger the OOM killer in a cgroup-limited container and read the kernel log.

## Interview questions
- What happens, step by step, when you run `ls` in a shell?
- What's the difference between a process and a thread?

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What are the four conditions required for a deadlock?
2. Why is a major page fault much slower than a minor one?
3. What does `fsync` guarantee that `write` does not?

## Resources
- *Operating Systems: Three Easy Pieces* — Arpaci-Dusseau (free); *The Linux Programming Interface* — Kerrisk.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Kernel and User Space** — I can explain it from first principles and apply it.
- [ ] **System Calls** — I can explain it from first principles and apply it.
- [ ] **Processes** — I can explain it from first principles and apply it.
- [ ] **Threads** — I can explain it from first principles and apply it.
- [ ] **Scheduling** — I can explain it from first principles and apply it.
- [ ] **Context Switching** — I can explain it from first principles and apply it.
- [ ] **Inter-Process Communication** — I can explain it from first principles and apply it.
- [ ] **Virtual Memory** — I can explain it from first principles and apply it.
- [ ] **Paging and Segmentation** — I can explain it from first principles and apply it.
- [ ] **Deadlocks** — I can explain it from first principles and apply it.
- [ ] **File Systems** — I can explain it from first principles and apply it.
