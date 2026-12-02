# 09 — Reliability and Fault Tolerance

> **Prerequisites:** 03 (transient vs permanent errors), 06 (idempotency), 08 (concurrency).
> **Connects to:** 12 (you need observability to know you're unreliable), 13 (failover, disaster recovery, deploys), 16 (retries in workers), 17 (RPO/RTO).
>
> **Learning objectives** — after this topic you can:
> 1. Explain why components fail and why failure must be designed for, not prevented.
> 2. Apply timeouts, retries with exponential backoff + jitter, circuit breakers, bulkheads, and graceful degradation.
> 3. Explain why retries are only safe for idempotent operations.
> 4. Define availability, SLOs, RPO/RTO, and plan disaster recovery.

---

## Goal

Design systems that **keep serving their most important function when parts fail**, that fail in predictable ways when they can't, and that recover without corrupting data.

## Why it matters (Motivation)

At scale, failure isn't an event — it's a constant background condition. Disks die, networks partition, dependencies slow down, deploys go wrong, cloud regions have incidents. A system of 20 components each 99.9% available, all required for a request, is only ~98% available (0.999²⁰). Reliability comes not from perfect parts but from **architecture that tolerates imperfect parts**.

The most dangerous failures aren't crashes — they're **slowness** (a hung dependency eats all your threads/connections) and **cascades** (one failure triggers retries that overload the next thing).

## Intuition

### Explain like I'm 12
If one bulb in old Christmas lights breaks, the whole string goes dark. Newer lights keep shining when one bulb breaks. Reliable software is like the newer lights: one broken piece shouldn't turn everything off.

### Analogy: a ship
- **Bulkheads:** the hull is divided into watertight compartments; one leak doesn't sink the ship.
- **Circuit breaker:** your home's breaker trips instead of letting a short circuit burn the house.
- **Timeout:** you don't wait at a bus stop forever — after 20 minutes you take an auto.
- **Graceful degradation:** a restaurant out of dessert still serves dinner.

### Mental model: how a cascade happens
```
 Payment provider slows (2s → 30s)
   → your request threads wait (no timeout)
     → connection pool exhausted
       → *every* endpoint (even /products) stalls
         → load balancer health checks fail → instances killed
           → remaining instances get more load → collapse
               ↑ clients retry immediately, doubling load (retry storm)
```
Every technique in this topic breaks one arrow in that chain.

### One memorable example
Your product page shows recommendations from an ML service. The ML service goes down. **Bad:** product page returns 500 — you lose sales because of a *nice-to-have*. **Good:** a 300 ms timeout + circuit breaker; the page renders without recommendations (or with cached "popular items"). The critical function — buying — survives.

## Theory

### 1. Vocabulary
- **Fault:** a component deviates from spec. **Failure:** the system stops providing service. Fault tolerance = faults don't become failures.
- **Availability** = uptime / total time. 99.9% ≈ 43.8 min/month down; 99.99% ≈ 4.4 min/month.
- **SLI** (indicator, e.g. % successful requests < 500 ms), **SLO** (target, e.g. 99.5%/30 days), **error budget** (the allowed 0.5%) — topic 12.
- **RPO** (max acceptable data loss, in time) and **RTO** (max acceptable downtime) — topic 17.
- **MTTR/MTBF:** mean time to recovery / between failures. Improving MTTR (detect + recover fast) is usually cheaper than improving MTBF.

### 2. Techniques

| Technique | Purpose | Key detail |
|---|---|---|
| **Timeouts** | Bound waiting | Every network call. Set from the dependency's p99 + margin, and below your caller's timeout (**deadline propagation**). |
| **Retries** | Recover from transient faults | Only for transient errors (503, timeouts, connection reset) **and** idempotent operations. Bounded attempts. |
| **Exponential backoff** | Give the dependency time to recover | delay = base × 2^attempt, capped |
| **Jitter** | Avoid synchronised retry waves | "Full jitter": delay = random(0, base × 2^attempt) |
| **Retry budget** | Stop retries multiplying load | E.g. retries ≤ 10% of requests; retry at one layer only |
| **Circuit breaker** | Stop calling an unhealthy dependency; fail fast | States: CLOSED → OPEN (after N failures) → HALF-OPEN (trial) → CLOSED |
| **Bulkheads** | Isolate resources | Separate pools/queues/concurrency limits per dependency or tenant |
| **Load shedding / backpressure** | Protect yourself when overloaded | Reject early (429/503) rather than queue unboundedly |
| **Graceful degradation** | Keep core function | Fallbacks: cache, defaults, feature off |
| **Health checks** | Detect bad instances | **Liveness** (restart me) vs **readiness** (don't send me traffic) |
| **Redundancy & failover** | Survive instance/zone loss | N+1 instances, multi-AZ DB with automatic failover |
| **Disaster recovery** | Survive region/data loss | Backups, PITR, cross-region replicas, runbooks, drills |

### 3. Retry math (why retries are dangerous)
3 layers each retrying 3 times = up to 3³ = **27× load** on the bottom dependency exactly when it's struggling. Rule: retry at **one** layer (usually closest to the failing call), with budgets.

### 4. Retry safety
A retry is safe only if the operation is idempotent (topic 06). Retrying a notification: worst case, a duplicate email. Retrying a transfer without an idempotency key: double money movement. Retrying after a **timeout** is the dangerous case — the first attempt may have succeeded.

### 5. Health checks done right
- **Liveness:** "is the process wedged?" — cheap, no dependency checks (otherwise a DB blip restarts every pod).
- **Readiness:** "can I serve traffic?" — may check critical dependencies; failing removes the instance from rotation without killing it.

### 6. Static stability
Design so that when a control plane/dependency fails, the system keeps running on its last-known-good state rather than needing the failed thing to recover (e.g. cached config, pre-provisioned capacity).

## Example

Checkout depends on: inventory (critical), payment (critical), tax calculation (critical but cacheable), recommendations (optional), analytics (optional, async).

| Dependency | Timeout | Retry | Breaker | Fallback |
|---|---|---|---|---|
| Inventory (own DB) | 2 s statement timeout | No (inside tx) | — | 503, retry later |
| Payment provider | 10 s | Yes, **with idempotency key**, max 2, backoff+jitter | Yes | If ambiguous → mark `PAYMENT_PENDING`, reconcile via webhook/poll |
| Tax service | 500 ms | 1 | Yes | Last cached rate table + flag for review |
| Recommendations | 300 ms | No | Yes | Omit section |
| Analytics | — | — | — | Fire-and-forget to queue; never on request path |

## Implementation

Timeout + retry with full jitter:

```ts
const sleep = (ms: number) => new Promise(r => setTimeout(r, ms));

export async function withRetry<T>(
  fn: (signal: AbortSignal) => Promise<T>,
  opts = { attempts: 3, baseMs: 100, capMs: 2_000, timeoutMs: 1_000, isRetryable: (e: any) => isTransient(e) },
): Promise<T> {
  let lastErr: unknown;
  for (let attempt = 0; attempt < opts.attempts; attempt++) {
    try {
      return await fn(AbortSignal.timeout(opts.timeoutMs));   // every attempt is bounded
    } catch (e) {
      lastErr = e;
      if (!opts.isRetryable(e) || attempt === opts.attempts - 1) break;
      const ceiling = Math.min(opts.capMs, opts.baseMs * 2 ** attempt);
      await sleep(Math.random() * ceiling);                     // full jitter
    }
  }
  throw lastErr;
}

const isTransient = (e: any) =>
  e?.name === "TimeoutError" || ["ECONNRESET", "ECONNREFUSED"].includes(e?.code) ||
  [502, 503, 504, 429].includes(e?.status);
```

Minimal circuit breaker:

```ts
export class CircuitBreaker {
  private failures = 0;
  private openedAt = 0;
  private state: "CLOSED" | "OPEN" | "HALF_OPEN" = "CLOSED";
  constructor(private threshold = 5, private coolDownMs = 10_000) {}

  async call<T>(fn: () => Promise<T>, fallback: () => T | Promise<T>): Promise<T> {
    if (this.state === "OPEN") {
      if (Date.now() - this.openedAt < this.coolDownMs) return fallback(); // fail fast
      this.state = "HALF_OPEN";                                           // let one trial through
    }
    try {
      const v = await fn();
      this.failures = 0; this.state = "CLOSED";
      return v;
    } catch (e) {
      if (++this.failures >= this.threshold || this.state === "HALF_OPEN") {
        this.state = "OPEN"; this.openedAt = Date.now();
      }
      return fallback();
    }
  }
}
// ponytail: single-process breaker; per-instance state is fine (each instance protects itself).
// Production libs (opossum, cockatiel) add rolling windows, metrics, and half-open concurrency limits.
```

Bulkhead via concurrency limit:

```ts
import pLimit from "p-limit";
const recsLimit = pLimit(20); // recommendations can never use more than 20 concurrent calls
const recs = await recsLimit(() => breaker.call(() => fetchRecs(userId), () => []));
```

Health endpoints:

```ts
app.get("/healthz", (_req, res) => res.sendStatus(200));                 // liveness: process OK
app.get("/readyz", async (_req, res) => {                                // readiness: can serve
  const ok = await db.query("SELECT 1").then(() => true, () => false);
  res.sendStatus(ok && !shuttingDown ? 200 : 503);
});
```

Graceful shutdown (deploys are the most common "failure"):

```ts
process.on("SIGTERM", async () => {
  shuttingDown = true;              // readiness → 503, LB stops sending traffic
  server.close();                   // stop accepting, finish in-flight
  await drainWorkers();
  await pool.end();
  process.exit(0);
});
```

## Common mistakes (where beginners get confused)

1. **No timeouts.** Node's `fetch` has no default timeout; many clients wait forever.
2. **Retrying non-idempotent operations**, especially after timeouts.
3. **Retrying at every layer** → exponential amplification.
4. **Retrying 4xx errors.**
5. **Backoff without jitter** → synchronised retry waves.
6. **Liveness checks that query the DB** → a DB blip restarts the whole fleet.
7. **Fallbacks that silently lie** — e.g. TerraSight serving mock data in production with no signal (your TerraSight project notes). Degrade *visibly*: log, metric, and ideally indicate degraded state.
8. **Unbounded queues** as "buffering" — they just delay the collapse and add latency.
9. **Untested failover/backups** — the DR plan fails during the disaster.

## Performance considerations

- Timeouts bound tail latency; without them p99 is "forever".
- Hedged requests (send a second request after p95 delay, take the first response) cut tail latency for idempotent reads at the cost of extra load (Dean & Barroso).
- Circuit breakers *improve* performance during incidents by failing fast instead of waiting.
- Load shedding keeps latency good for admitted requests instead of terrible for all.
- Every retry is extra load; track retry rate as a metric.

## Real-world applications

- **Your projects:** aiagent's `FallbackStore` for critical writes and TerraSight's mock fallback (your project-notes index, strength #4) — graceful degradation; but recall weakness #5: make degradation loud. Sajawat on Cloud Run (your Sajawat project notes) — graceful SIGTERM handling matters because Cloud Run scales instances down constantly.
- Netflix popularised circuit breakers (Hystrix) and chaos engineering (Chaos Monkey).
- AWS's "Exponential Backoff and Jitter" analysis is the canonical reference for retry design.

## Interview insight

- "A downstream service is slow. What happens to your service and how do you protect it?" → timeouts, breaker, bulkhead, fallback, load shedding.
- "Why add jitter?" "Is it safe to retry this?" → idempotency.
- "Liveness vs readiness?"
- "Design for 99.99% availability" → redundancy across zones, no single points of failure, fast detection/rollback, error budgets — and the honest cost.
- "What's RPO/RTO for this system and how do you achieve it?"

## Research insight

- **Gray, "Why Do Computers Stop and What Can Be Done About It?" (1985)** — early empirical failure analysis; process pairs, transactions.
- **Dean & Barroso, "The Tail at Scale" (CACM 2013)** — tail latency in fan-out systems; hedged requests.
- **Brooker, "Exponential Backoff and Jitter" (AWS Architecture Blog, 2015).**
- **Bronson et al., "Metastable Failures in Distributed Systems" (HotOS 2021)** — systems that stay broken after the trigger is removed (retry storms sustaining overload).
- **Nygard, *Release It!*** — stability patterns (circuit breaker, bulkhead) originated/popularised here. **Google SRE book** — SLOs, error budgets.
- **Open problems:** predicting and preventing metastable failures; automatic tuning of timeouts/retry policies; correlated failures across "independent" redundancy.

## Summary

- Parts will fail; design so faults don't become failures.
- **Every network call gets a timeout.** Retry only transient errors on idempotent operations, with capped exponential backoff + jitter, at one layer, within a budget.
- Circuit breakers fail fast; bulkheads contain blast radius; load shedding protects the core.
- Degrade gracefully — and *visibly*.
- Liveness ≠ readiness. Shut down gracefully. Test failover and restores.

## Quiz

1. A service has 3 layers, each retrying failed calls 3 times. Worst-case load multiplier on the bottom dependency?
   <details><summary>Hint</summary>Attempts per layer multiply.</details>
2. Why is retrying after a timeout more dangerous than retrying after a 503?
   <details><summary>Hint</summary>Which one tells you the operation did *not* happen?</details>
3. What goes wrong if the liveness probe checks the database?
   <details><summary>Hint</summary>The DB has a 30-second failover. What does the orchestrator do to every pod?</details>
4. Explain the three circuit-breaker states and what triggers each transition.
   <details><summary>Hint</summary>Failure threshold, cool-down, trial request.</details>
5. Your recommendations fallback returns `[]`. How would anyone know the recommendation service has been down for two days?
   <details><summary>Hint</summary>Topic 12.</details>

## Challenge

Take a service of yours that calls an external API (aiagent → OpenAI/Sheets, personal-cfo → model backend, or Sajawat → payment/notifications). (a) Draw its dependency table like the Example (timeout/retry/breaker/fallback). (b) Implement timeouts and retry-with-jitter for one dependency, plus a breaker with a visible degraded-mode metric/log. (c) Use a fault injector (a fake that hangs, 503s, or resets connections) to show the service stays up and responsive. Bring the table, code and a short before/after latency/error comparison.

## Explain it back (Feynman check)

Explain to a 12-year-old the Christmas-lights difference and the ship's watertight compartments. Then explain to an interviewer the cascade diagram above and which technique breaks each arrow.

## Mastery checklist

- [ ] Every network call I write has a timeout.
- [ ] I can state when a retry is safe and implement backoff + jitter.
- [ ] I can explain and implement a circuit breaker and a bulkhead.
- [ ] I can design graceful degradation that's visible in monitoring.
- [ ] I know liveness vs readiness and implement graceful shutdown.
- [ ] I can define SLO, error budget, RPO, RTO with examples.
- [ ] I've completed the fault-injection challenge.
