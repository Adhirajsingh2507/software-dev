# 11 — Performance and Scalability

> **Prerequisites:** Big-O, 05 (indexes, query plans), 09 (backpressure, load shedding).
> **Connects to:** 12 (measuring), 16 (async processing), 13 (scaling infrastructure), 01 (performance NFRs).
>
> **Learning objectives** — after this topic you can:
> 1. Distinguish latency, throughput, and utilisation, and reason with percentiles.
> 2. Apply Little's Law and basic queueing intuition to capacity planning.
> 3. Find bottlenecks by measuring (profiling, `EXPLAIN`, USE/RED) instead of guessing.
> 4. Fix common problems: N+1 queries, missing indexes, over-fetching, event-loop blocking, connection exhaustion.
> 5. Choose caching strategies and scaling approaches with their trade-offs.

---

## Goal

Meet **explicit performance requirements under realistic load**, and protect the system when demand exceeds capacity — using measurement, not intuition.

## Why it matters (Motivation)

Slow is a bug users feel. Studies by large e-commerce companies consistently link added latency to lower conversion. But the deeper reason: performance problems become **availability** problems. A slow query holds a connection longer; held connections exhaust the pool; an exhausted pool stalls every request. Performance and reliability are the same problem at different load levels.

The framework's key sentence: *performance isn't making an endpoint fast — it's meeting requirements under realistic workload and protecting the system when demand exceeds capacity.*

## Intuition

### Explain like I'm 12
A school canteen. **Latency** = how long you wait for your lunch. **Throughput** = how many kids get lunch per minute. If more kids arrive than the canteen can serve, the line grows forever — adding more kids doesn't get more lunches served, it just makes everyone wait longer. You fix it by finding the slowest step (maybe just the cash counter), not by making everything faster.

### Analogy: a highway
Throughput is cars per hour; latency is your trip time. At low traffic, trip time is constant. As the road nears capacity, trip time explodes — a tiny increase in cars causes a huge jam. Systems behave the same way: latency is flat until ~70–80% utilisation, then shoots up.

### Mental model: the latency curve
```
 latency
   │                                   ╱
   │                                 ╱
   │                              ╱
   │                         _.-'
   │______________________.-'
   └──────────────────────────────────── utilisation
   0%                     70%   90% 100%
   Don't plan to run hot. Headroom IS the performance budget.
```

### One memorable example
A product listing page: 1 query for 50 products, then 1 query **per product** for its images = **51 queries** (N+1). At 2 ms each, 102 ms — fine in dev with 5 products. In production with 50 products and a busy DB at 10 ms each: 510 ms, and 51× the DB load. Fix: one batched query (`WHERE product_id = ANY($1)`) → 2 queries total.

## Theory

### 1. Metrics
- **Latency:** time per request. Report **percentiles** — p50 (typical), p95, p99 (tail). Averages hide pain: if 1% of requests take 10 s, the average looks fine while 1 in 100 users suffers.
- **Throughput:** requests/second (RPS).
- **Utilisation:** % of a resource busy (CPU, DB connections, disk I/O).
- **Saturation:** queued work waiting for a resource.
- **Error rate:** fast errors are not performance wins.

Why tails matter: a page that makes 20 backend calls, each with p99 = 1 s, hits at least one slow call on ~18% of page loads (1 − 0.99²⁰).

### 2. Little's Law
**L = λ × W** — average items in the system = arrival rate × average time in system.
200 RPS × 0.25 s = 50 concurrent requests in flight. If each needs a DB connection for the whole request, you need ~50 connections — or shorter connection holds. Use it to size pools, workers, and queues.

### 3. Amdahl's Law
Speed-up is limited by the part you *don't* improve. Making a step that's 10% of the request 10× faster saves only 9%. **Profile first; optimise the biggest slice.**

### 4. Finding bottlenecks
- **USE method** (per resource): Utilisation, Saturation, Errors. (Brendan Gregg)
- **RED method** (per service): Rate, Errors, Duration.
- **Tools:** `EXPLAIN (ANALYZE, BUFFERS)`, `pg_stat_statements`, Node `--cpu-prof`/clinic.js/0x flame graphs, `--inspect` heap snapshots, APM traces (topic 12), `perf_hooks.monitorEventLoopDelay`.

### 5. Common problems and fixes

| Problem | Symptom | Fix |
|---|---|---|
| Missing index | Seq Scan on big table | Index on filter+sort columns |
| N+1 queries | Many tiny queries per request | Batch (`= ANY`), JOIN, DataLoader |
| Over-fetching | Large payloads, `SELECT *` | Select needed columns; paginate |
| Deep OFFSET | Slow deep pages | Keyset pagination |
| Event-loop blocking | All requests slow together; high event-loop lag | Move CPU work to worker threads/queue; avoid sync I/O, huge `JSON.parse` |
| Connection exhaustion | Timeouts waiting for pool | Shorter transactions; right-size pool; PgBouncer |
| Memory leak | RSS grows until OOM | Heap snapshots; unbounded caches/maps/listeners |
| Chatty services | Many sequential network calls | Parallelise (`Promise.all`), batch APIs, co-locate |
| Synchronous slow work | Request takes seconds | 202 + background job (topic 16) |

### 6. Caching
- **Where:** browser/CDN → reverse proxy → app memory → distributed cache (Redis) → DB buffer cache.
- **Patterns:** cache-aside (read: cache → miss → DB → fill), write-through, write-behind.
- **Invalidation:** TTLs; explicit delete on write; versioned keys. "There are only two hard things…"
- **Dangers:** stale data, **stampede** (many misses at once → coalesce or lock), unbounded memory, caching per-user data under a shared key (**data leak**), caching errors.
- Cache only what's measured to be hot and expensive.

### 7. Scaling
- **Vertical:** bigger machine. Simple; has a ceiling; no code changes.
- **Horizontal:** more instances behind a load balancer. Requires **stateless** app servers (state in DB/Redis/object storage) — your watch-list item #2.
- **Database scaling order:** indexes/queries → connection pooling → caching → read replicas → partitioning → sharding (last resort).
- **Async processing & queues** smooth spikes.
- **Backpressure:** when downstream is slow, slow down or reject upstream rather than queue unboundedly.
- **CDN** for static assets and cacheable responses — the cheapest scaling there is.

## Example

Capacity estimate for a sale: expect 1,000 RPS peak on `GET /products/:id`, p95 target 200 ms.
- Measured: 40 ms app CPU, 1 DB query of 5 ms, 1 Redis hit 1 ms.
- Little's Law: 1,000 × 0.05 s ≈ 50 concurrent requests — Node handles this per instance if CPU allows.
- CPU: 40 ms CPU per request → one core does ~25 RPS?! That's the bottleneck. Profile: 32 ms is rendering a huge JSON with unused fields. Trim payload → 6 ms CPU → ~160 RPS/core → 8 cores + 30% headroom ≈ 11 cores → 6 two-vCPU instances.
- Add CDN caching (`Cache-Control: public, max-age=60`) for anonymous product pages → origin load drops ~90%.
The measurement changed the plan: the problem was serialisation, not the DB.

## Implementation

Fix N+1:

```ts
// ❌ N+1
const products = await db.query("SELECT id, name FROM products WHERE category_id=$1 LIMIT 50", [cat]);
for (const p of products.rows) {
  p.images = (await db.query("SELECT url FROM images WHERE product_id=$1", [p.id])).rows;
}

// ✅ 2 queries
const ids = products.rows.map(p => p.id);
const { rows: imgs } = await db.query(
  "SELECT product_id, url FROM images WHERE product_id = ANY($1::uuid[])", [ids]);
const byProduct = Map.groupBy(imgs, i => i.product_id);       // Node 21+
for (const p of products.rows) p.images = byProduct.get(p.id) ?? [];
```

Cache-aside with stampede protection (single-flight per key within a process):

```ts
const inflight = new Map<string, Promise<unknown>>();

export async function cached<T>(key: string, ttlSec: number, load: () => Promise<T>): Promise<T> {
  const hit = await redis.get(key);
  if (hit) return JSON.parse(hit) as T;
  if (inflight.has(key)) return inflight.get(key) as Promise<T>;   // coalesce concurrent misses
  const p = load()
    .then(async v => { await redis.set(key, JSON.stringify(v), "EX", ttlSec); return v; })
    .finally(() => inflight.delete(key));
  inflight.set(key, p);
  return p;
}
// ponytail: coalescing is per-process; across N instances you still get up to N loads per miss.
// Upgrade path: Redis lock or stale-while-revalidate if the loader is very expensive.
```

Measure event-loop delay (a key Node health signal):

```ts
import { monitorEventLoopDelay } from "node:perf_hooks";
const h = monitorEventLoopDelay({ resolution: 20 }); h.enable();
setInterval(() => { metrics.gauge("event_loop_p99_ms", h.percentile(99) / 1e6); h.reset(); }, 10_000);
```

Offload CPU work:

```ts
import { Worker } from "node:worker_threads";
// e.g. image resize, PDF generation, big CSV parse → worker thread or, better, a background job (topic 16)
```

Load test (k6):

```js
import http from "k6/http";
export const options = {
  scenarios: { peak: { executor: "constant-arrival-rate", rate: 1000, timeUnit: "1s", duration: "5m", preAllocatedVUs: 200 } },
  thresholds: { http_req_duration: ["p(95)<200", "p(99)<500"], http_req_failed: ["rate<0.01"] },
};
export default () => http.get(`${__ENV.BASE}/v1/products/${randomId()}`);
```
(`constant-arrival-rate` avoids coordinated omission: requests keep arriving on schedule even if the server slows down.)

## Common mistakes (where beginners get confused)

1. **Optimising without measuring.** Guessed bottlenecks are usually wrong.
2. **Reporting averages.** Use p95/p99.
3. **Testing with tiny datasets** — 100 rows hide every missing index.
4. **Caching as the first fix** instead of fixing the query. Caches add invalidation bugs and hide root causes.
5. **Blocking the event loop** (sync crypto, big JSON, regex on big strings, `fs.readFileSync` in handlers).
6. **Huge connection pools** "for performance" — Postgres slows with too many connections.
7. **Stateful app servers** that can't scale horizontally.
8. **Load testing with closed-loop clients** that slow down when the server does (coordinated omission → optimistic numbers).
9. **Micro-optimising code** while making 50 sequential network calls.

## Performance considerations

This whole topic *is* performance considerations. Two meta-points:
- **Set budgets from NFRs** (topic 01): a p95 target per endpoint, enforced in load tests in CI/pre-release.
- **Keep headroom**: run at ≤ 60–70% utilisation for latency-sensitive services; autoscale on leading signals (concurrency, queue depth) rather than lagging ones.

## Real-world applications

- **Your projects:** TerraSight's unpaginated `select("*")` (your TerraSight project notes) and your watch-list item #6 "works on small data"; personal-cfo's cost-aware routing (0–2 LLM calls per query — performance *and* cost) (your personal-cfo project notes); track_project's bounded drop-old queue trading completeness for latency (your track_project project notes); TerraSight's stateless backend that scales horizontally for free.
- CDNs serve a large share of all web traffic — the most leveraged performance tool.
- DataLoader (from Facebook's GraphQL work) exists specifically to kill N+1.

## Interview insight

- "This endpoint is slow. How do you investigate?" → reproduce, measure (APM trace, `EXPLAIN`, profiler), find biggest slice, fix, re-measure.
- "Why p99 and not average?" → fan-out math.
- Back-of-envelope estimation: QPS, storage/day, bandwidth, number of servers — expected in every system design round. Little's Law is a superpower here.
- "How do you scale a read-heavy system?" → cache, CDN, replicas, denormalised read models.
- "What is a cache stampede?" "What's N+1?"

## Research insight

- **Dean & Barroso, "The Tail at Scale" (CACM 2013).**
- **Little, "A Proof for the Queuing Formula: L = λW" (Operations Research 1961).**
- **Gunther's Universal Scalability Law** — models contention and coherency costs limiting horizontal scaling.
- **Gil Tene, "How NOT to Measure Latency"** (talk) — coordinated omission.
- **Brendan Gregg, *Systems Performance*; the USE method.**
- **Open problems:** autoscaling that anticipates rather than reacts; performance regression detection in CI with noisy measurements; cost-performance optimisation (cloud bills as a first-class metric).

## Summary

- Measure percentiles, throughput, utilisation, saturation. Averages lie.
- Little's Law sizes pools and fleets; Amdahl's Law says optimise the biggest slice.
- Most backend slowness is DB access patterns: missing indexes, N+1, over-fetching, deep offsets, long transactions.
- In Node, protect the event loop.
- Cache deliberately (invalidation, stampedes, per-user leaks); scale horizontally only with stateless servers.
- Keep headroom; protect the system with backpressure and load shedding when demand exceeds capacity.

## Quiz

1. Your service gets 300 RPS and average latency is 200 ms. How many requests are in flight on average? What if latency degrades to 2 s?
   <details><summary>Hint</summary>L = λW. Then think about your pool size.</details>
2. Why can a page have bad user experience when every backend service has a great p50?
   <details><summary>Hint</summary>Fan-out and tails.</details>
3. CPU is 20%, yet p99 latency is terrible and all requests slow down together. What Node-specific cause should you check first?
   <details><summary>Hint</summary>One thread runs all JavaScript.</details>
4. Name two ways caching can cause a *security* bug.
   <details><summary>Hint</summary>Keys and TTLs after permission changes.</details>
5. Why should you prefer keyset pagination for an infinite feed?
   <details><summary>Hint</summary>Cost of deep pages and stability under inserts.</details>

## Challenge

Seed a Postgres table with **5 million orders** (realistic distribution across 1,000 tenants). Build `GET /orders?tenant=…&status=…&sort=-createdAt&limit=50` naively (no index, OFFSET). Load-test it with k6 at a fixed arrival rate and record p50/p95/p99 and DB CPU. Then fix step by step — index, keyset pagination, column selection, caching for the hot tenant — re-measuring after each. Bring a table of numbers per step and the `EXPLAIN ANALYZE` before/after.

## Explain it back (Feynman check)

Explain the canteen analogy and why the line grows forever when arrivals exceed service rate. Then explain to an interviewer why you'd run a latency-sensitive service at 60% CPU rather than 95%.

## Mastery checklist

- [ ] I reason with p50/p95/p99, not averages.
- [ ] I can apply Little's Law and Amdahl's Law to real numbers.
- [ ] I profile and `EXPLAIN` before optimising.
- [ ] I can spot and fix N+1, missing indexes, event-loop blocking, pool exhaustion.
- [ ] I can design a cache including invalidation and stampede handling.
- [ ] I can do a back-of-envelope capacity estimate.
- [ ] I've completed the 5 M-row challenge with measurements.
