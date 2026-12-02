# 10 — Testing Strategy

> **Prerequisites:** 01 (acceptance criteria), 02 (edge cases), 03 (failure paths). Basic Vitest/Jest.
> **Connects to:** 08 (concurrency tests), 09 (fault injection), 13 (CI runs the suite), 06 (contract tests), 15 (tests enable refactoring).
>
> **Learning objectives** — after this topic you can:
> 1. Design a layered test suite and justify where each kind of test belongs.
> 2. Write deterministic tests for success **and** failure paths.
> 3. Choose correctly between fakes, stubs, mocks, and real dependencies.
> 4. Use property-based, contract, fuzz, and mutation testing where they pay off.
> 5. Evaluate a test suite's quality beyond line coverage.

---

## Goal

Build a test suite that gives **fast, trustworthy confidence** that the system meets its requirements — including how it behaves when things go wrong — so that you can change code without fear.

## Why it matters (Motivation)

Tests aren't about proving code works today; you can check that by hand once. Tests are about **tomorrow**: every refactor, dependency upgrade, and new feature risks breaking something that used to work. Without tests, every change is a gamble and teams slow down out of fear. With bad tests (flaky, slow, coupled to implementation), teams slow down out of frustration.

And: most catastrophic failures live in error-handling paths (Yuan et al. — topic 02). A suite that only tests happy paths tests the part least likely to hurt you.

## Intuition

### Explain like I'm 12
Before a school play, you rehearse. You don't only rehearse when everything goes right — you practise what to do if someone forgets a line or a prop falls. Tests are rehearsals for your code, including rehearsing the disasters.

### Analogy: car manufacturing
- **Unit tests:** test each part on the bench (does this brake pad grip?).
- **Integration tests:** test parts together (do brakes + wheel + hydraulics stop the wheel?).
- **End-to-end tests:** a test driver drives the full car around the track.
- **Load/stress tests:** drive it at max weight up a mountain in summer.
- **Crash tests (fault injection/security):** deliberately smash it to see what survives.
You need all of them, in different quantities — benches are cheap and fast, crash tests are expensive.

### Mental model: the test pyramid (and its honest variant)
```
            ▲  E2E (few)            slow, brittle, realistic
           ▲▲▲  API/integration     ← for backends, this layer gives the most
          ▲▲▲▲▲   (many)               confidence per test: real DB, real HTTP
         ▲▲▲▲▲▲▲ Unit (many)        fast, focused on pure logic & rules
```
For database-heavy backends, many teams use a "testing trophy" shape — weighted toward integration tests against a real database — because most bugs live in the interaction between code and data.

### One memorable example
A payment feature with 100% line coverage that only tests "payment succeeds" will happily ship a double-charge bug. The tests that matter are: rejected payment, timeout, duplicate request, provider outage, concurrent request, and inconsistent provider response. **Coverage measures what ran, not what was checked.**

## Theory

### 1. Test types (from the framework)

| Type | Verifies | Speed | Typical tooling |
|---|---|---|---|
| Unit | Pure functions, domain rules | ms | Vitest/Jest |
| Integration | Module + real DB/queue | 10–100 ms | Vitest + Testcontainers/Docker Postgres |
| API | HTTP contract & behaviour | 10–100 ms | supertest / fetch against app factory |
| End-to-end | Whole user journey via UI | seconds | Playwright |
| Regression | Old bugs stay fixed | — | Any — add a test per bug fixed |
| Performance / load / stress | Latency, throughput, limits | minutes | k6, autocannon |
| Security | Vulns, authz | — | Authz tests per role, ZAP, dependency audit |
| Acceptance | Business requirements | — | Given/When/Then from topic 01 |
| Contract | Provider/consumer agree on API | fast | Pact, OpenAPI schema validation |

### 2. Test doubles
- **Dummy:** placeholder, never used.
- **Stub:** returns canned answers.
- **Fake:** working lightweight implementation (in-memory repo, fake payment provider).
- **Mock:** records calls so you can assert *interactions*.
- **Spy:** wraps a real thing and records.

Rule of thumb: **use real dependencies you own** (your DB — in a container) and **fake dependencies you don't** (Stripe, OpenAI, email) at the port boundary from topic 04. Over-mocking tests your mocks, not your code; mocks of your own DB miss constraint, transaction and SQL bugs.

### 3. Properties of good tests (FIRST + more)
**F**ast, **I**ndependent (no order dependence), **R**epeatable (deterministic), **S**elf-validating (pass/fail, no eyeballing), **T**imely. Plus: test **behaviour, not implementation** (refactors shouldn't break tests); one reason to fail; clear names that read as specs.

### 4. Determinism
Flaky tests destroy trust. Sources: real time (`Date.now()`), randomness, shared DB state, network, ordering of async work, timeouts. Fixes: inject a clock, seed RNGs, isolate DB per test (transaction rollback or truncate), fake external network, await conditions not sleeps.

### 5. Advanced techniques
- **Property-based testing:** state an invariant ("for any cart, total ≥ 0 and = Σ lines − discount"), let the framework generate hundreds of inputs and shrink failures to a minimal case (fast-check).
- **Fuzzing:** random/mutated inputs to find crashes (parsers, upload handlers).
- **Mutation testing:** the tool introduces small bugs (`<` → `<=`); if no test fails, your tests are weak (Stryker). Measures test *strength*, unlike coverage.
- **Contract testing:** consumer declares expectations; provider verifies them in CI — catches breaking API changes (topic 06) without full E2E.
- **Snapshot testing:** useful for stable serialised output; dangerous when people blindly update snapshots.

### 6. Fixtures and factories
Factories (`makeUser({ role: "ADMIN" })`) with sensible defaults keep tests short and focused on what matters. Avoid giant shared fixtures that every test depends on.

## Example

Test plan for **"apply discount code at checkout"**:

| Kind | Case |
|---|---|
| Unit | percent/fixed math; never negative (property test); rounding to paise |
| Integration | valid code applied; expired → 422; exhausted → 409; wrong tenant → 404; case-insensitive |
| Concurrency | single-use code, 20 parallel checkouts → exactly 1 succeeds |
| API | error envelope shape; status codes; idempotent retry returns same order |
| Security | customer can't create codes (403); code from tenant B rejected in tenant A |
| Regression | the bug from last month (stacking two codes) stays fixed |
| E2E | one Playwright journey: add item → apply code → pay (fake provider) → see confirmation |

## Implementation

App-factory + real Postgres integration test:

```ts
// test/setup.ts — one container per test run; clean state per test.
import { PostgreSqlContainer } from "@testcontainers/postgresql";
let container: Awaited<ReturnType<PostgreSqlContainer["start"]>>;
beforeAll(async () => {
  container = await new PostgreSqlContainer("postgres:16").start();
  process.env.DATABASE_URL = container.getConnectionUri();
  await runMigrations();
}, 60_000);
afterEach(async () => { await db.query("TRUNCATE orders, discount_codes, users RESTART IDENTITY CASCADE"); });
afterAll(async () => { await container.stop(); });
```

```ts
// discount.api.test.ts
import request from "supertest";
import { createApp } from "../src/app";           // app factory: no listen()
import { FakePaymentProvider } from "../src/modules/payments/fake.adapter";

const payments = new FakePaymentProvider();
const app = createApp({ payments, clock: fixedClock("2026-12-01T10:00:00Z") }); // injected clock

it("rejects an expired code with 422 and a stable error code", async () => {
  const user = await makeUser();
  await makeDiscount({ code: "WINTER", expiresAt: "2026-11-30T23:59:59Z" });
  const res = await request(app).post("/v1/checkout")
    .set(authHeader(user)).set("Idempotency-Key", "k1")
    .send({ items: [{ sku: "RING-1", qty: 1 }], code: "winter" });
  expect(res.status).toBe(422);
  expect(res.body.error.code).toBe("DISCOUNT_EXPIRED");
});

it("treats a payment timeout as PENDING, not FAILED, and does not double charge on retry", async () => {
  payments.nextCall("timeout-after-success");     // the ambiguous-outcome edge case
  const user = await makeUser();
  const send = () => request(app).post("/v1/checkout").set(authHeader(user))
    .set("Idempotency-Key", "same-key").send({ items: [{ sku: "RING-1", qty: 1 }] });
  const first = await send();
  const retry = await send();
  expect(first.body.status).toBe("PAYMENT_PENDING");
  expect(payments.chargeCount("same-key")).toBe(1);
  expect(retry.body.id).toBe(first.body.id);
});
```

Property-based unit test:

```ts
import fc from "fast-check";
it("discounted total is never negative and never exceeds original", () => {
  fc.assert(fc.property(
    fc.integer({ min: 0, max: 10_000_000 }),
    fc.oneof(
      fc.record({ kind: fc.constant("PERCENT" as const), value: fc.integer({ min: 0, max: 100 }) }),
      fc.record({ kind: fc.constant("FIXED" as const), value: fc.integer({ min: 0, max: 10_000_000 }) })),
    (total, code) => {
      const out = applyDiscount(total, code);
      return out >= 0 && out <= total;
    }));
});
```

CI ordering: lint/typecheck → unit → integration/API (parallel, containerised) → build → E2E smoke on staging. Fail fast; keep the main suite under ~10 minutes.

## Common mistakes (where beginners get confused)

1. **Happy-path-only suites.**
2. **Chasing 100% coverage** instead of meaningful assertions. Coverage is a floor-finder ("this code is never run"), not a quality score.
3. **Mocking your own database** — misses constraints, transactions, SQL errors.
4. **Testing implementation details** (private methods, exact call sequences) → tests break on every refactor.
5. **Shared mutable test state** → order-dependent, flaky tests.
6. **`sleep(1000)` to wait for async work.** Poll for the condition with a timeout instead.
7. **Ignoring flaky tests** ("just re-run"). Each flaky test trains the team to ignore red builds.
8. **No test for the bug you just fixed.**
9. **Real network calls to third parties** in CI.

## Performance considerations

- Suite speed is a productivity feature: slow suites get skipped. Parallelise by file; reuse one DB container; isolate with transactions or per-worker schemas.
- Integration tests with Testcontainers add seconds of startup — amortise across the run.
- Performance tests need production-like data volumes and realistic traffic shapes; measure p95/p99, not averages (topic 11). Beware coordinated omission in load tools.
- Run expensive suites (load, mutation, full E2E) nightly or pre-release, not on every commit.

## Real-world applications

- **Your projects:** aiagent's 41 Vitest files (your aiagent project notes); TerraSight's range-sweeping safety regressions (your TerraSight project notes) — essentially property-style tests over a parameter range; personal-cfo's EchoBackend fake (your personal-cfo project notes); Sajawat's `createApp()` factory enabling supertest (your Sajawat project notes). Your trajectory here is strong — next step is failure-path and concurrency tests.
- Google's large-scale test infrastructure and "Software Engineering at Google" describe test sizes (small/medium/large) by resources used rather than by name.
- Property-based testing found long-standing bugs in real systems (e.g. QuickCheck's use in telecom/automotive at Quviq).

## Interview insight

- "How would you test this function/endpoint?" → partitions/boundaries, failure paths, concurrency, authz per role.
- "Mock vs stub vs fake?" "When would you not mock?"
- "Is 100% coverage a good goal?" → no; explain mutation testing.
- "A test is flaky. What do you do?" → quarantine, find nondeterminism source, fix; never ignore.
- "How do you test code that depends on time / randomness / a third-party API?" → injection.

## Research insight

- **Yuan et al. (OSDI 2014)** — testing error handlers would have prevented most catastrophic failures they studied.
- **Claessen & Hughes, "QuickCheck" (ICFP 2000)** — property-based testing.
- **DeMillo, Lipton & Sayward, "Hints on Test Data Selection: Help for the Practicing Programmer" (IEEE Computer 1978)** — introduced mutation testing.
- **Luo et al., "An Empirical Analysis of Flaky Tests" (FSE 2014)** — root causes of flakiness (async wait, concurrency, order dependency).
- **Open problems:** test oracles for ML/LLM outputs (how do you assert "good answer"?); automatic test generation that finds *meaningful* bugs; deterministic simulation testing for distributed systems.

## Summary

- Layer tests: many unit + integration/API (real DB), few E2E, periodic load/security.
- Test **failure paths, edge cases, concurrency and authorization**, not just success.
- Use real dependencies you own, fakes for those you don't, mocks sparingly.
- Determinism is non-negotiable: inject clock/random, isolate state, no real network.
- Coverage finds untested code; mutation testing measures test strength.

## Quiz

1. Why is mocking the database in a repository test usually a mistake? Name two bug classes it hides.
   <details><summary>Hint</summary>Constraints and…</details>
2. A test uses `await sleep(500)` before asserting a job ran. What's wrong and what's the fix?
   <details><summary>Hint</summary>CI machine is slow today.</details>
3. Your suite has 95% coverage, yet mutation testing kills only 40% of mutants. What does that tell you?
   <details><summary>Hint</summary>Code ran, but…</details>
4. Write (in words) a property for a "sort orders by createdAt desc" function.
   <details><summary>Hint</summary>Two properties: about order, and about contents.</details>
5. Where in the pyramid does "customer from tenant A cannot read tenant B's order" belong, and why?
   <details><summary>Hint</summary>It needs real auth middleware and a real query.</details>

## Challenge

Pick **one endpoint** in Sajawat or aiagent. Write the test plan table (like the Example) with ≥ 12 cases across ≥ 5 kinds. Implement: 2 unit (one property-based), 4 integration/API (incl. 2 failure paths and 1 authz), 1 concurrency test. Then run a mutation-testing tool (Stryker) on the module and report the mutation score before and after adding your tests. Bring the plan, tests, and scores.

## Explain it back (Feynman check)

Explain the car-manufacturing analogy to a 12-year-old, then explain to an interviewer why 100% coverage can still ship a double-charge bug — and what tests would catch it.

## Mastery checklist

- [ ] I can design a layered test plan for any feature.
- [ ] I write failure-path, concurrency and authorization tests by default.
- [ ] I can explain dummy/stub/fake/mock/spy and when to use each.
- [ ] My tests are deterministic (clock, randomness, DB isolation).
- [ ] I can write a property-based test and explain mutation testing.
- [ ] I've completed the challenge with a mutation score.
