# 16 — Background Jobs and Asynchronous Processing

> **Prerequisites:** 05 (transactions), 06 (idempotency), 08 (`SKIP LOCKED`, concurrency), 09 (retries, backoff).
> **Connects to:** 04 (event-driven architecture), 11 (async for performance), 12 (queue monitoring), 14 (erasure workflows), 21 (multi-system deletion).
>
> **Learning objectives** — after this topic you can:
> 1. Decide which work belongs off the request path and why.
> 2. Explain delivery semantics (at-most-once, at-least-once, "effectively once") and design idempotent consumers.
> 3. Implement a reliable job queue with retries, backoff, dead-letter handling, and stuck-job recovery.
> 4. Solve the dual-write problem with the transactional outbox.
> 5. Coordinate multi-step processes with sagas and compensation.

---

## Goal

Move slow, unreliable, or bulk work out of HTTP requests into a system that **guarantees the work eventually happens exactly as intended** — despite crashes, duplicates, retries, and out-of-order delivery.

## Why it matters (Motivation)

- **Latency:** users shouldn't wait 8 s for a PDF invoice or an email provider's API.
- **Reliability:** if the email provider is down, the order should still succeed and the email should go out later.
- **Load smoothing:** a burst of 10,000 uploads becomes a steady stream workers can handle (backpressure).
- **Scale:** heavy CPU work (video, image, ML inference) scales on separate workers.

But async moves you firmly into distributed systems: messages get duplicated, workers crash mid-job, and "did it happen?" becomes a real question.

## Intuition

### Explain like I'm 12
At a restaurant, the waiter doesn't cook your food while you stand at the counter. They write your order on a ticket, pin it up, and the kitchen works through tickets. If a cook drops a ticket, someone else picks it up. If a ticket gets pinned twice, a good kitchen notices it's the same order and doesn't cook two meals.

### Analogy: a postal service
- **Queue** = post office sorting room.
- **At-least-once delivery** = the post office promises your letter arrives, but might deliver a duplicate if it isn't sure.
- **Idempotent consumer** = you keep a list of letters you've already handled and ignore repeats.
- **Dead-letter queue** = the "undeliverable mail" room — a human looks at it.

### Mental model: the job lifecycle
```
            enqueue                claim (lock)          success
 producer ─────────► [QUEUED] ──────────────► [RUNNING] ──────────► [DONE]
                        ▲                         │  failure (transient)
                        │   backoff + jitter      │
                        └──────── [RETRY] ◄───────┤
                                                  │  attempts exhausted / permanent error
                                                  └──────────► [DEAD] ─► alert + human
               worker crash while RUNNING → lease expires → back to QUEUED (→ job runs AGAIN)
```
The last line is the key fact: **a job can always run more than once**. Design for it.

### One memorable example
Order placed → "send confirmation email" job. Worker sends the email, then crashes before marking the job done. The lease expires; another worker picks it up; the customer gets **two emails**. Annoying but acceptable. Now replace "send email" with "pay the seller ₹50,000" — the same crash pattern pays twice. The fix is the same in both cases: an **idempotency key per side effect**, recorded atomically.

## Theory

### 1. What goes async
Emails/SMS/push, invoice/PDF generation, report exports, image/video processing, webhooks *to* partners, search indexing, analytics events, bulk notifications, data imports, scheduled tasks (billing runs, retention cleanup), long ML inference.
**Stays sync:** anything the user needs the result of *now* to proceed (validation, payment authorisation decision, inventory reservation).

### 2. Delivery semantics
- **At-most-once:** fire and forget; may lose messages. OK for metrics sampling.
- **At-least-once:** retry until acknowledged; may duplicate. **The practical default for almost every queue.**
- **Exactly-once:** not achievable end-to-end across independent systems in general. What you can build is **effectively-once processing** = at-least-once delivery + **idempotent consumer**.

### 3. Idempotent consumers
- Dedup table keyed by message/job ID (`INSERT … ON CONFLICT DO NOTHING`) in the **same transaction** as the business effect.
- Natural idempotency: `UPDATE … SET status='SHIPPED' WHERE status='PAID'` (state guards — topic 08).
- Pass idempotency keys to external APIs (`refund:${orderId}`).

### 4. The dual-write problem & the transactional outbox
`INSERT order` then `publish("order.placed")` — two systems, no shared transaction. Crash between them → order without event (or event without order if reversed).
**Outbox:** in the same DB transaction as the business write, insert the event into an `outbox` table. A relay process reads unpublished outbox rows and publishes them (at-least-once), marking them sent. Alternative: change data capture (Debezium) on the outbox/WAL.

### 5. Retries, backoff, dead letters
- Retry transient failures with exponential backoff + jitter (topic 09) and a max attempt count.
- Classify errors: **permanent** (invalid data, 4xx) → dead-letter immediately; **transient** → retry.
- **Dead-letter queue (DLQ):** failed-for-good jobs with error context; alert when non-empty; tooling to inspect, fix, and replay.
- **Poison messages:** a message that crashes every worker — must be isolated (attempt counter incremented *before* processing).

### 6. Leases, visibility timeouts, stuck jobs
A claimed job gets a lease (`locked_until`). If the worker dies, the lease expires and the job becomes claimable again. Long jobs must **heartbeat** to extend their lease, or the job will run twice concurrently.

### 7. Ordering
Most queues don't guarantee global order. Options: partition by key (Kafka partitions; per-entity ordering), version numbers on events (consumer ignores older versions), or design consumers to be order-insensitive (fetch current state on receipt).

### 8. Sagas (multi-step workflows)
A long business process across services/steps with no global transaction: each step has a **compensating action** (reserve inventory ↔ release; charge ↔ refund). On failure, run compensations for completed steps. Orchestrated (a coordinator drives steps) or choreographed (services react to events). Durable workflow engines (Temporal, AWS Step Functions, Inngest) persist the state machine for you.

### 9. Scheduling and priorities
Cron-like schedules (with a lock so only one instance runs each tick), delayed jobs (`run_at`), priorities or separate queues for urgent vs bulk work (bulkheads, topic 09), rate-limited queues for third-party APIs.

### 10. Tooling options
- **Postgres-backed queues** (pg-boss, Graphile Worker, or your own with `SKIP LOCKED`) — transactional enqueue with your business data; great default at small–medium scale.
- **Redis-backed** (BullMQ) — fast, rich features; enqueue not transactional with your DB (use outbox).
- **Brokers:** RabbitMQ (routing), SQS (managed, visibility timeout), Kafka (log, replay, partitions, high throughput), Google Pub/Sub, Cloud Tasks.

## Example

Order placed → three async effects:

```
 POST /orders  ── single DB transaction ──────────────────────────────┐
   INSERT orders …                                                     │
   INSERT outbox (event_type='order.placed', payload={orderId}) ───────┘
 → 201 to user (fast)

 Outbox relay ─► jobs: send_confirmation_email(orderId)
                      generate_invoice_pdf(orderId)
                      notify_seller(orderId)
 Each job: idempotent (dedup by job id / natural key), retried w/ backoff, DLQ on exhaustion.
```
If the email provider is down for an hour, emails go out an hour late; orders never fail because of it.

## Implementation

Postgres job table:

```sql
CREATE TABLE jobs (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  queue         text NOT NULL,
  dedup_key     text,                                        -- e.g. 'invoice:ord_71c'
  payload       jsonb NOT NULL,
  status        text NOT NULL DEFAULT 'QUEUED' CHECK (status IN ('QUEUED','RUNNING','DONE','DEAD')),
  attempts      int  NOT NULL DEFAULT 0,
  max_attempts  int  NOT NULL DEFAULT 8,
  run_at        timestamptz NOT NULL DEFAULT now(),
  locked_until  timestamptz,
  last_error    text,
  trace_parent  text,                                        -- carry the trace across the async hop (topic 12)
  created_at    timestamptz NOT NULL DEFAULT now(),
  UNIQUE (queue, dedup_key)
);
CREATE INDEX jobs_ready ON jobs (queue, run_at) WHERE status IN ('QUEUED','RUNNING');
```

Enqueue inside the business transaction (outbox and queue in one):

```ts
await tx.query(
  `INSERT INTO jobs (queue, dedup_key, payload, trace_parent)
   VALUES ('invoice', $1, $2, $3) ON CONFLICT (queue, dedup_key) DO NOTHING`,
  [`invoice:${order.id}`, { orderId: order.id }, currentTraceParent()]);
```

Worker loop with leases, backoff, DLQ:

```ts
const LEASE_SEC = 60;

async function claim(queue: string, n = 5) {
  const { rows } = await db.query(
    `WITH next AS (
       SELECT id FROM jobs
       WHERE queue = $1 AND run_at <= now()
         AND (status = 'QUEUED' OR (status = 'RUNNING' AND locked_until < now()))  -- recover crashed jobs
       ORDER BY run_at
       FOR UPDATE SKIP LOCKED
       LIMIT $2)
     UPDATE jobs j SET status='RUNNING', attempts = attempts + 1,                -- count BEFORE running (poison msgs)
                       locked_until = now() + make_interval(secs => $3)
     FROM next WHERE j.id = next.id
     RETURNING j.*`, [queue, n, LEASE_SEC]);
  return rows;
}

async function runOne(job: Job, handler: (payload: any, job: Job) => Promise<void>) {
  try {
    await handler(job.payload, job);                                         // handler MUST be idempotent
    await db.query("UPDATE jobs SET status='DONE', locked_until=NULL WHERE id=$1", [job.id]);
  } catch (e: any) {
    const permanent = e instanceof AppError && e.status < 500;
    const exhausted = job.attempts >= job.max_attempts;
    if (permanent || exhausted) {
      await db.query("UPDATE jobs SET status='DEAD', last_error=$2 WHERE id=$1", [job.id, String(e?.stack ?? e)]);
      metrics.inc("jobs_dead_total", { queue: job.queue });                  // alert on this
    } else {
      const delaySec = Math.random() * Math.min(3600, 2 ** job.attempts * 5); // full jitter, capped
      await db.query(
        `UPDATE jobs SET status='QUEUED', locked_until=NULL, last_error=$2,
                run_at = now() + make_interval(secs => $3) WHERE id=$1`,
        [job.id, String(e?.message ?? e), delaySec]);
    }
  }
}

export async function workLoop(queue: string, handler: Handler, signal: AbortSignal) {
  while (!signal.aborted) {                                                  // stops cleanly on SIGTERM
    const jobs = await claim(queue);
    if (jobs.length === 0) { await sleep(1000); continue; }
    await Promise.all(jobs.map(j => runOne(j, handler)));
  }
}
// ponytail: polling every 1s; add LISTEN/NOTIFY for lower latency, or adopt pg-boss/Graphile Worker
// when you need cron, priorities, and a dashboard rather than growing this by hand.
```

Idempotent handler with an external side effect:

```ts
async function sendInvoiceEmail({ orderId }: { orderId: string }) {
  const order = await orders.get(orderId);
  if (order.invoiceEmailSentAt) return;                                       // already done → no-op
  await emailProvider.send({ to: order.email, template: "invoice", idempotencyKey: `invoice-email:${orderId}` });
  await orders.markInvoiceEmailSent(orderId);                                 // tiny window remains → provider key covers it
}
```

## Common mistakes (where beginners get confused)

1. **Assuming exactly-once delivery.** Every consumer must tolerate duplicates.
2. **Dual writes** (DB commit, then publish) without an outbox.
3. **Enqueuing before the transaction commits** → worker runs, can't find the row (or finds a rolled-back one).
4. **Non-idempotent handlers** with external side effects.
5. **Unlimited retries** or retrying permanent errors → infinite loops, DLQ never used.
6. **No DLQ alerting** — dead jobs pile up silently.
7. **Leases shorter than job duration** without heartbeats → same job running twice concurrently.
8. **Fire-and-forget promises in request handlers** (`sendEmail(); return res.json(...)`) — lost on crash/deploy, errors unhandled. Use a durable queue.
9. **Huge payloads in messages** — put an ID in the message; fetch data in the consumer.
10. **Assuming order** of events.

## Performance considerations

- Worker concurrency = throughput lever; bounded by downstream limits (DB pool, third-party rate limits). Use Little's Law to size.
- Monitor **queue depth** and **age of oldest job** — the age is the user-visible delay and the best alert signal.
- Postgres queues are fine for thousands of jobs/second with `SKIP LOCKED` and good indexes; clean up `DONE` rows (partition or periodic delete) to avoid table bloat.
- Batch where possible (one email API call for 100 recipients).
- Separate queues per priority/workload so a bulk export can't starve password-reset emails.

## Real-world applications

- **Your projects:** aiagent handles webhook duplicates via dedup — that's the idempotent-consumer pattern (your aiagent project notes); track_project's bounded drop-old queue is an in-memory, latency-first queue — great for video frames, wrong for orders (your track_project project notes); Sajawat's `NotificationProvider` seam (your Sajawat project notes) is where a durable queue + outbox would plug in.
- Stripe/GitHub webhook senders are background job systems with retries over days.
- Uber built Cadence (now Temporal) to make long-running workflows durable.

## Interview insight

- "How do you guarantee an email is sent after an order is placed?" → outbox + at-least-once + idempotent consumer.
- "Exactly-once delivery — possible?" → explain why not end to end, and "effectively-once".
- "A worker crashes halfway through a job. What happens?" → leases, retries, idempotency, compensation.
- "Design a notification system / video processing pipeline / bulk export" — classic system-design prompts that are really this topic.
- "What's a dead-letter queue and how do you operate it?"

## Research insight

- **Garcia-Molina & Salem, "Sagas" (SIGMOD 1987)** — long-lived transactions with compensation.
- **Kreps, Narkhede & Rao, "Kafka: a Distributed Messaging System for Log Processing" (NetDB 2011).**
- **Kleppmann, *DDIA* ch. 11 (stream processing) & ch. 12 (end-to-end argument for idempotence).**
- **Saltzer, Reed & Clark, "End-to-End Arguments in System Design" (1984)** — why dedup must ultimately happen at the endpoints.
- **Open problems:** exactly-once semantics within streaming systems (Kafka transactions, Flink) and their limits at system boundaries; durable execution as a programming model; debugging and tracing async flows.

## Summary

- Move slow/unreliable/bulk work off the request path to a durable queue.
- Assume **at-least-once**; make consumers **idempotent** → effectively-once.
- Use the **transactional outbox** to avoid dual-write inconsistency.
- Bounded retries with backoff + jitter; classify permanent vs transient; DLQ with alerts.
- Leases + heartbeats recover crashed jobs; never assume ordering.
- Sagas + compensations for multi-step workflows.

## Quiz

1. Why isn't "exactly-once delivery" something you can rely on between your queue and an email provider?
   <details><summary>Hint</summary>Crash after the provider accepts, before you ack.</details>
2. Explain the dual-write problem and two ways to solve it.
   <details><summary>Hint</summary>Outbox; CDC; (or enqueue in the same DB).</details>
3. Why increment `attempts` when claiming rather than after failure?
   <details><summary>Hint</summary>What if the job crashes the whole worker process every time?</details>
4. A job takes 5 minutes, the lease is 60 s. What happens, and two fixes?
   <details><summary>Hint</summary>Heartbeat; longer lease; split the job.</details>
5. Events `price.updated(v3)` and `price.updated(v2)` arrive in that order. How should the consumer handle it?
   <details><summary>Hint</summary>Versions.</details>

## Challenge

Build a **Postgres-backed job system** for Sajawat order side effects (email, invoice PDF, seller notification) using the outbox pattern. Requirements: transactional enqueue; ≥ 3 workers concurrently with `SKIP LOCKED`; retries with backoff + jitter; DLQ with a metric and a replay script; stuck-job recovery. Then **prove it**: kill a worker with `kill -9` mid-job, inject a provider that fails 50% of the time, and show (with counts) that every order gets exactly one effective invoice and email. Bring code and the experiment log.

## Explain it back (Feynman check)

Explain the restaurant ticket system to a 12-year-old, including what happens if a ticket is pinned twice. Then explain to an interviewer why "the worker crashed after sending but before marking done" is unavoidable, and how idempotency makes it harmless.

## Mastery checklist

- [ ] I can decide sync vs async for any operation and justify it.
- [ ] I can explain delivery semantics and implement idempotent consumers.
- [ ] I can implement the transactional outbox.
- [ ] I can build a queue with leases, retries, backoff, DLQ, and stuck-job recovery.
- [ ] I can design a saga with compensations.
- [ ] I monitor queue depth and oldest-job age.
- [ ] I've completed the crash-and-chaos challenge.
