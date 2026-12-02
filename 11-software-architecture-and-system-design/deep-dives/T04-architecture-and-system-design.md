# 04 — Architecture and System Design

> **Prerequisites:** 01 (architecture serves requirements), basic OOP/modules in TypeScript.
> **Connects to:** 05 (data ownership per module), 06 (contracts between modules), 15 (maintainability), 16 (event-driven/async), 17 (multi-tenancy is an architectural decision).
>
> **Learning objectives** — after this topic you can:
> 1. Explain coupling and cohesion and use them to judge any structure.
> 2. Apply separation of concerns, SOLID (especially SRP and DIP), DRY and KISS — and know when each is misapplied.
> 3. Compare monolith, modular monolith, microservices, layered, hexagonal/clean, event-driven and serverless styles, and choose with justification.
> 4. Draw module boundaries around business capabilities, not technical layers.

---

## Goal

Structure software so that **change is cheap**: a new requirement should touch few places, a failure should stay contained, and a new developer should find things where they expect them.

## Why it matters (Motivation)

Code that works today is easy. Code that can still be changed safely in two years is hard. Architecture is the set of decisions that are **expensive to reverse** — module boundaries, data ownership, communication style, deployment units. Get them wrong and every feature becomes a cross-cutting change, every bug fix risks three other things, and the team slows to a crawl.

The problem it solves: **managing complexity over time and across people.**

## Intuition

### Explain like I'm 12
A messy bedroom where everything is in one pile works fine when you have ten things. When you have a thousand, you can't find anything, and grabbing your shoes knocks over your homework. So you get drawers: one for socks, one for books. Architecture is choosing the drawers — and the rule that socks never go in the book drawer.

### Analogy: a city
- **Monolith** = one giant building. Easy to walk between rooms; one fire alarm affects everyone.
- **Modular monolith** = one building with firewalls between departments and clear doors. Still one address, one foundation.
- **Microservices** = separate buildings connected by roads. Each can be rebuilt independently, but now you need roads, traffic lights, postal service, and you can get stuck in traffic.

### Mental model: coupling and cohesion
```
  HIGH COHESION, LOW COUPLING (goal)        LOW COHESION, HIGH COUPLING (pain)
  ┌────────┐   ┌────────┐                    ┌────────┐───┌────────┐
  │ Orders │──►│Payments│                    │ Utils  │╳╳╳│Helpers │
  │ ●●●●●● │   │ ●●●●●● │                    │ ● ○ △ ◇│╳╳╳│ ○ ● ◇ △│
  └────────┘   └────────┘                    └────────┘───└────────┘
  related stuff together,                    unrelated stuff together,
  few narrow connections                     everything depends on everything
```
**Cohesion:** do things in a module belong together (change for the same reason)? **Coupling:** how much does a module need to know about another to work? Nearly every principle below is a technique for raising cohesion or lowering coupling.

### One memorable example
Sajawat is a **modular monolith** (your Sajawat project notes): one deployable, but `orders`, `catalog`, `auth`, `crm` modules each with controller/service/repository layers and clear boundaries. For a 200–300 product store, microservices would add network calls, distributed transactions, and N deploy pipelines — all cost, no benefit. The boundaries are what matter; the deployment units can come later.

## Theory

### 1. Principles

| Principle | Meaning | Misapplication to avoid |
|---|---|---|
| **Separation of concerns** | Different responsibilities in different places (HTTP ≠ business rules ≠ SQL). | Splitting into so many layers that one change touches seven files. |
| **SRP** (Single Responsibility) | A module has one *reason to change* (one stakeholder). | "One function per file." SRP is about reasons to change, not size. |
| **OCP** (Open/Closed) | Extend behaviour by adding code, not editing stable code. | Plugin architectures for things that change once a year. |
| **LSP** (Liskov) | Subtypes must honour the parent's contract. | Subclass that throws `NotSupported` for a parent method. |
| **ISP** (Interface Segregation) | Clients shouldn't depend on methods they don't use. | — |
| **DIP** (Dependency Inversion) | High-level policy depends on abstractions; details (DB, HTTP clients) implement them. | An interface for every class "just in case" (one implementation = usually no interface). |
| **DRY** | One authoritative place for each piece of *knowledge*. | Merging two pieces of code that look alike but change for different reasons → wrong abstraction. |
| **KISS / YAGNI** | Simplest thing that meets requirements; don't build for imagined futures. | Ignoring known, near-term requirements in the name of simplicity. |

**Parnas's rule (1972):** decompose by *design decisions likely to change* — hide each behind a module interface. This is still the best single idea in architecture.

### 2. Architecture styles

| Style | Shape | Choose when | Cost |
|---|---|---|---|
| **Monolith** | One codebase, one deploy, no internal boundaries enforced | Prototype, tiny team | Becomes a "big ball of mud" without discipline |
| **Modular monolith** | One deploy, strongly bounded modules, each owns its data | **Default for new products**; small–medium teams | Requires discipline to keep boundaries (lint rules help) |
| **Microservices** | Many independently deployable services over the network | Many teams needing independent deploys; very different scaling needs per component | Network failures, distributed data, observability, ops overhead |
| **Layered** | Presentation → application → domain → infrastructure | Most CRUD-heavy business apps | Can become "anaemic" pass-through layers |
| **Hexagonal / Ports & Adapters** | Domain core; ports (interfaces); adapters (DB, HTTP, queue) plug in | Domain logic worth protecting; need to swap infra/test in isolation | More indirection |
| **Clean / Onion** | Same idea as hexagonal, with concentric dependency rule (deps point inward) | Same | Same |
| **Event-driven** | Components communicate by publishing/consuming events | Decoupled reactions (email after order), audit streams, integration | Eventual consistency, ordering, debugging difficulty |
| **Serverless** | Functions invoked per event; provider manages servers | Spiky/low traffic, glue code, scheduled jobs | Cold starts, vendor lock-in, limits on duration/connections |

These are not mutually exclusive: a modular monolith can use hexagonal modules internally and publish events.

### 3. Conway's Law
"Organisations design systems that mirror their communication structure" (Conway, 1968). Microservices work when the org has independent teams; with one team, they create coordination overhead with no organisational benefit.

### 4. Domain-Driven Design (the useful core)
- **Ubiquitous language:** code uses the business's words (`Order.cancel()`, not `updateStatus(3)`).
- **Bounded context:** a boundary within which a term has one meaning. "Customer" in Billing ≠ "Customer" in Support. Module boundaries ≈ bounded contexts.
- **Aggregate:** a cluster of objects changed together under one invariant and one transaction (an `Order` with its `OrderLines`).

### 5. Module boundary rules (practical)
1. Each module **owns its tables**. Others don't query them directly.
2. Modules talk via a **public interface** (function calls in a monolith; APIs/events across services).
3. No circular dependencies between modules.
4. Shared "utils" stay tiny and generic; business logic never goes there.

## Example

An order flow in a modular monolith:

```
 HTTP ─► orders/controller ─► orders/service ─┬─► orders/repository ─► orders tables
                                               │
                                               ├─► payments.publicApi.charge()   (interface call)
                                               │
                                               └─► events.publish("order.placed")
                                                         │
                                       notifications/handler (subscribes) ─► email job
```
- `orders` never imports `payments/repository` — only `payments`' public API.
- `notifications` doesn't know `orders` exists beyond the event schema. Adding SMS later touches only `notifications`.
- If one day payments needs independent scaling, its public API becomes an HTTP/gRPC API — **the boundary already exists**, so extraction is mechanical.

## Implementation

Folder shape (TypeScript):

```
src/
  modules/
    orders/
      index.ts            ← the module's PUBLIC API (only thing others may import)
      orders.controller.ts
      orders.service.ts   ← business rules
      orders.repository.ts
      orders.schema.ts    ← zod input contracts
      orders.test.ts
    payments/
      index.ts
      payment-provider.ts ← port (interface)
      razorpay.adapter.ts ← adapter (implementation)
      fake.adapter.ts     ← adapter for tests
  shared/                 ← logging, config, errors — no business logic
  app.ts                  ← composition root: wires adapters into services
```

Dependency inversion where it earns its keep — at an **external boundary**:

```ts
// payments/payment-provider.ts — the port, owned by the domain.
export interface PaymentProvider {
  charge(input: { orderId: string; amountPaise: number; idempotencyKey: string }):
    Promise<{ providerRef: string; status: "SUCCEEDED" | "FAILED" | "PENDING" }>;
}

// orders/orders.service.ts — depends on the abstraction, not Razorpay.
export function makeOrderService(deps: { repo: OrderRepo; payments: PaymentProvider; events: EventBus }) {
  return {
    async place(cmd: PlaceOrder) {
      const order = await deps.repo.create(cmd);
      const result = await deps.payments.charge({
        orderId: order.id, amountPaise: order.totalPaise, idempotencyKey: `order:${order.id}`,
      });
      /* …state transition, publish event… */
    },
  };
}

// app.ts — composition root. The ONLY place that knows concrete types.
const orders = makeOrderService({ repo: pgOrderRepo, payments: new RazorpayAdapter(cfg), events: bus });
```

Enforce boundaries mechanically, not by hope: ESLint `no-restricted-imports` (or `eslint-plugin-boundaries` / `dependency-cruiser`) to forbid `modules/*/!(index)` imports across modules.

## Common mistakes (where beginners get confused)

1. **Premature microservices.** Distributed systems problems (topics 08, 09, 16) without the organisational need.
2. **Layer-first folders** (`controllers/`, `services/`, `models/` at top level). Every feature touches every folder; boundaries are invisible. Prefer **feature/module-first**, layers inside.
3. **Shared database between "services".** Two services writing the same tables = a distributed monolith: all the costs of both.
4. **Interfaces with one implementation** that will never have a second. Indirection without payoff. Exception: external boundaries you'll fake in tests.
5. **DRY across bounded contexts.** Merging Billing's and Support's "Customer" into one model couples two teams forever.
6. **"Utils" god-module** that everything imports and that grows business logic.
7. **Confusing architecture with folder count.** "The objective is clear boundaries, not many folders or services."

## Performance considerations

- In-process calls cost nanoseconds; network calls cost milliseconds and can fail. Splitting a chatty module across a network can multiply latency 1000×.
- Microservices allow **independent scaling**, which matters only when components have genuinely different load profiles (e.g. video transcoding vs. user profiles).
- Event-driven designs improve request latency (work moves off the request path) at the cost of *eventual* consistency.
- Abstraction layers in TS/Node have negligible runtime cost; don't avoid good structure for "performance" — measure (topic 11).

## Real-world applications

- **Your projects:** your "swappable backends behind a seam" strength — `GEMMA_BACKEND`, aiagent's `AiClient`/`SheetsClient`/`Db`, TerraSight's Supabase-or-mock, Sajawat's `PaymentProvider` — is DIP/hexagonal ports in practice (your project-notes index). aiagent's composition-root DI (your aiagent project notes); Sajawat's app factory (your Sajawat project notes).
- Shopify famously runs a very large **modular monolith** (Ruby) with enforced component boundaries rather than splitting into hundreds of services.
- Amazon's move to services was driven by team independence (the "two-pizza team"), i.e. Conway's law.

## Interview insight

- "Monolith or microservices for this startup?" → modular monolith, with reasons; name the signals that would justify extraction (independent scaling, independent team cadence, fault isolation needs).
- "Explain dependency inversion with an example." → port/adapter for an external service, and how it enables testing.
- "How do you keep a monolith from becoming a big ball of mud?" → module ownership of data, public APIs, enforced import rules, ADRs.
- System design rounds expect you to draw boundaries around *capabilities* and state *data ownership*.

## Research insight

- **Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules" (CACM 1972)** — information hiding. The foundational paper.
- **Conway, "How Do Committees Invent?" (1968)** — Conway's Law.
- **Moseley & Marks, "Out of the Tar Pit" (2006)** — essential vs accidental complexity; state as the main source of complexity.
- **Evans, *Domain-Driven Design* (2003)**; **Ousterhout, *A Philosophy of Software Design*** — "deep modules": simple interface, powerful implementation.
- **Open problems:** measuring architecture quality objectively; automatically detecting architecture erosion; when exactly service extraction pays off (mostly anecdote, little rigorous evidence).

## Summary

- Architecture = decisions expensive to reverse. Goal: cheap change, contained failure, findable code.
- Judge structure by **cohesion and coupling**.
- Default to a **modular monolith**: modules by business capability, each owning its data, talking through public interfaces.
- Use DIP/ports where a dependency is external or swappable — not everywhere.
- Microservices solve organisational scaling problems and add distributed-systems problems.

## Quiz

1. Define coupling and cohesion. Which principle in the table primarily raises cohesion? Which lowers coupling?
   <details><summary>Hint</summary>One is about "reasons to change"; one is about "depend on abstractions".</details>
2. Two functions in Billing and Support look identical. Should you merge them? What question decides it?
   <details><summary>Hint</summary>Will they always change for the same reason, at the same time?</details>
3. What's a "distributed monolith" and how do you accidentally build one?
   <details><summary>Hint</summary>Think shared databases and synchronous call chains.</details>
4. Why does a modular monolith make later extraction to microservices easier?
   <details><summary>Hint</summary>What is the hardest part of splitting a service, and has it already been done?</details>
5. When is an interface with a single implementation justified?
   <details><summary>Hint</summary>What do tests need to replace?</details>

## Challenge

Draw the module map of **Sajawat or aiagent**: every module, its public API, the tables it owns, and every cross-module dependency (arrow). Then: (a) find one boundary violation (a module reaching into another's internals or tables); (b) write an ADR (Architecture Decision Record — Context / Decision / Consequences) for fixing it; (c) add a lint rule that would have prevented it. Bring the diagram, ADR, and rule.

## Explain it back (Feynman check)

Explain to a non-engineer why a 3-person startup shouldn't build 12 microservices — using the city analogy — and what would have to be true for them to change their mind.

## Mastery checklist

- [ ] I can evaluate any codebase in terms of coupling and cohesion.
- [ ] I can explain each SOLID principle *and* its common misuse.
- [ ] I can compare the 8 architecture styles and pick one with justification.
- [ ] I structure code by module/capability with enforced public APIs.
- [ ] I can explain Conway's law and how it relates to microservices.
- [ ] I've drawn and critiqued the architecture of one of my own projects.
