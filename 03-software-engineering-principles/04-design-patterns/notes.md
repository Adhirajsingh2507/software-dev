# 03.04 — Design Patterns

> **Domain:** [03 — Software Engineering Principles](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Recognise patterns in real codebases and apply them only when you have the problem they solve.

## Topic map

| Topic | What you must understand |
|---|---|
| **Factory** | Encapsulate object creation (e.g. choosing a payment adapter from config). |
| **Abstract Factory** | Create families of related objects (UI kits per platform, cloud provider SDKs). |
| **Builder** | Step-by-step construction of complex objects (query builders, test-data builders). |
| **Singleton** | One instance; often an anti-pattern (hidden global state) — prefer DI. |
| **Prototype** | Create objects by cloning (JavaScript's prototype chain). |
| **Adapter** | Wrap an incompatible interface (third-party SDK → your port). |
| **Facade** | A simple interface over a complex subsystem. |
| **Decorator** | Add behaviour without modifying the original (middleware, logging wrappers). |
| **Proxy** | A stand-in that controls access (caching, lazy loading, auth, remote proxies). |
| **Composite** | Tree structures treated uniformly (UI components, file systems). |
| **Strategy** | Swap algorithms at runtime (pricing rules, retry policies). |
| **Observer** | Subscribers notified of events (EventEmitter, pub/sub). |
| **Command** | Encapsulate a request as an object (undo, job queues). |
| **State** | Behaviour changes with internal state (order lifecycle state machines). |
| **Template Method** | Algorithm skeleton with overridable steps. |
| **Chain of Responsibility** | Pass a request along handlers (Express middleware chain). |

## Practice
- Find five of these patterns in Express, NestJS, or your own projects and write one paragraph on each.
- Implement the order lifecycle with the State pattern, then as a transition table; compare.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Which pattern is Express middleware an example of?
2. Why is Singleton often considered an anti-pattern?
3. Adapter vs Facade — what's the difference in intent?

## Resources
- *Design Patterns* — Gamma, Helm, Johnson, Vlissides (GoF); refactoring.guru (free, illustrated).

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Factory** — I can explain it from first principles and apply it.
- [ ] **Abstract Factory** — I can explain it from first principles and apply it.
- [ ] **Builder** — I can explain it from first principles and apply it.
- [ ] **Singleton** — I can explain it from first principles and apply it.
- [ ] **Prototype** — I can explain it from first principles and apply it.
- [ ] **Adapter** — I can explain it from first principles and apply it.
- [ ] **Facade** — I can explain it from first principles and apply it.
- [ ] **Decorator** — I can explain it from first principles and apply it.
- [ ] **Proxy** — I can explain it from first principles and apply it.
- [ ] **Composite** — I can explain it from first principles and apply it.
- [ ] **Strategy** — I can explain it from first principles and apply it.
- [ ] **Observer** — I can explain it from first principles and apply it.
- [ ] **Command** — I can explain it from first principles and apply it.
- [ ] **State** — I can explain it from first principles and apply it.
- [ ] **Template Method** — I can explain it from first principles and apply it.
- [ ] **Chain of Responsibility** — I can explain it from first principles and apply it.
