# 02.02 — Object-Oriented Programming

> **Domain:** [02 — Programming Languages and Paradigms](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T04 — Architecture & system design (SOLID, DIP, ports & adapters)](../../11-software-architecture-and-system-design/deep-dives/T04-architecture-and-system-design.md)

## Learning objectives
- Use OOP to model domains with clear boundaries.
- Prefer composition and interfaces over deep inheritance.

## Topic map

| Topic | What you must understand |
|---|---|
| **Classes and Objects** | State + behaviour; constructors; identity vs equality. |
| **Encapsulation** | Hide internal state; expose invariant-preserving methods. |
| **Abstraction** | Expose *what*, hide *how*; deep vs shallow modules. |
| **Inheritance** | Is-a relationships; the fragile base class problem; the Liskov substitution principle. |
| **Polymorphism** | Subtype (dynamic dispatch), parametric (generics), ad-hoc (overloading). |
| **Interfaces** | Contracts without implementation; structural typing in TypeScript vs nominal typing in Java. |
| **Composition** | Has-a relationships; build behaviour from parts; "favour composition over inheritance". |
| **Dependency Injection** | Pass dependencies in rather than constructing them; enables testing and swapping (your aiagent seams). |

## Practice
- Model a payment system with a `PaymentProvider` interface, two implementations, and a fake for tests.
- Refactor an inheritance hierarchy into composition.

## Interview questions
- Explain Liskov substitution with an example that violates it.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why is a `Square extends Rectangle` class problematic?
2. What does structural typing allow in TypeScript that Java's nominal typing doesn't?
3. How does dependency injection make code testable?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Classes and Objects** — I can explain it from first principles and apply it.
- [ ] **Encapsulation** — I can explain it from first principles and apply it.
- [ ] **Abstraction** — I can explain it from first principles and apply it.
- [ ] **Inheritance** — I can explain it from first principles and apply it.
- [ ] **Polymorphism** — I can explain it from first principles and apply it.
- [ ] **Interfaces** — I can explain it from first principles and apply it.
- [ ] **Composition** — I can explain it from first principles and apply it.
- [ ] **Dependency Injection** — I can explain it from first principles and apply it.
