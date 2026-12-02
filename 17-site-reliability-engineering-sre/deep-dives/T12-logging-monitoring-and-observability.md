# 12 — Logging, Monitoring, and Observability

> **Prerequisites:** 03 (request IDs in errors), 09 (SLOs), 11 (percentiles, RED/USE).
> **Connects to:** 13 (deploy verification, rollbacks), 16 (queue monitoring), 07 (audit/security logs), 19 (instrument before shipping).
>
> **Learning objectives** — after this topic you can:
> 1. Explain the roles of logs, metrics, and traces, and when each answers a question best.
> 2. Write structured logs with correlation IDs and without sensitive data.
> 3. Instrument services with metrics (RED/USE) and distributed tracing (OpenTelemetry).
> 4. Define SLIs/SLOs and design alerts that are actionable, not noisy.
> 5. Distinguish operational logs from audit logs.

---

## Goal

Make the system **explain itself**: when something goes wrong — or a customer says "my payment failed" — you can find out what happened, where, why, and how many users are affected, *without deploying new code to find out*.

## Why it matters (Motivation)

You can't fix what you can't see. Without observability:
- incidents are detected by customers, not alerts;
- debugging means guessing, adding `console.log`, and redeploying;
- you can't tell if a deploy made things worse;
- "is it just me?" support tickets take days.

**Monitoring** tells you *that* something is wrong (known failure modes). **Observability** lets you ask *new* questions about *why* — including failure modes you didn't predict.

## Intuition

### Explain like I'm 12
A car dashboard shows speed and fuel (metrics). A trip diary says "at 3:05 we stopped for petrol" (logs). A GPS track shows the exact route you drove through every town (trace). If the car breaks down, you want all three.

### Analogy: a hospital
- **Metrics** = vital signs monitor: heart rate, blood pressure over time. Cheap, continuous, alarms when out of range.
- **Logs** = the doctors' notes: detailed events with context.
- **Traces** = the patient's path through the hospital: reception → triage → X-ray (waited 40 min!) → doctor.
- **Alerts** = the monitor beeping — only useful if it beeps for real emergencies.

### Mental model: three pillars, one ID
```
 user request ── requestId / traceId = 4bf92f… ─────────────────────────────────┐
   │                                                                             │
   ├─ METRICS: http_requests_total{route="/checkout",status="503"} ++  (aggregate, cheap)
   ├─ TRACE:   checkout 820ms ─┬─ db.query 12ms                        (one request's path)
   │                           └─ payment.charge 790ms ← !!
   └─ LOGS:    {"level":"error","traceId":"4bf92f…","msg":"payment timeout",
                "provider":"razorpay","orderId":"ord_71c"}               (details)
  Metrics say THAT. Traces say WHERE. Logs say WHY. The shared ID links them.
```

### One memorable example
Customer: "My payment failed at 2:14 pm." With observability: support finds their `requestId` from the error screen (topic 03 envelope) → trace shows `payment.charge` took 10 s and timed out → logs show the provider returned a 504 → dashboard shows the provider's error rate spiked to 30% from 2:10–2:20 → affected 412 users → reconciliation job confirms 37 were actually charged and their orders need completing. Without it: "We can't reproduce the issue."

## Theory

### 1. Logs
- **Structured** (JSON), not free text: `{ level, time, msg, requestId, traceId, userId, tenantId, route, durationMs, err }`. Searchable and aggregatable.
- **Levels:** `error` (needs attention), `warn` (unexpected but handled — e.g. degraded mode), `info` (business events, request summaries), `debug` (off in prod by default).
- **Correlation:** every log line within a request carries the same request/trace ID (use `AsyncLocalStorage` so you don't pass it manually).
- **Never log:** passwords, tokens, full card numbers, secrets, raw request bodies with PII. Redact at the logger level.
- **Volume/cost:** logs are the most expensive pillar per insight. Sample noisy success logs; keep all errors.

### 2. Metrics
- Numeric time series with labels: **counters** (requests, errors), **gauges** (queue depth, pool in-use), **histograms** (latency → percentiles).
- **RED** for services: Rate, Errors, Duration. **USE** for resources: Utilisation, Saturation, Errors. Google's **four golden signals**: latency, traffic, errors, saturation.
- **Cardinality:** each unique label combination is a separate series. Never label by `userId` or `orderId` — use logs/traces for that.
- **Business metrics** too: orders/minute, payment success rate, signups. Often the first sign of a problem.

### 3. Traces
- A **trace** = tree of **spans** (operation, start, duration, attributes, status) across services.
- **Context propagation:** W3C `traceparent` header carries the trace ID across HTTP calls and (in message metadata) across queues.
- **OpenTelemetry (OTel):** vendor-neutral standard API/SDK + auto-instrumentation for HTTP, Express, pg, Redis, etc. Export to Jaeger, Tempo, Honeycomb, Datadog, Cloud Trace…
- **Sampling:** head (decide at start, e.g. 10%) or tail (decide after, keep all errors/slow traces).

### 4. SLIs, SLOs, error budgets
- **SLI:** a ratio measured from the user's view: `good events / valid events` (e.g. checkout requests that return non-5xx within 1 s).
- **SLO:** target over a window: 99.5% over 28 days.
- **Error budget:** 0.5% allowed badness. If burned, slow down risky launches and invest in reliability; if unspent, you can move faster.
- Choose SLOs from user expectations, not from what the system happens to achieve.

### 5. Alerting
- **Alert on symptoms** (SLO burn, user-facing errors/latency), not causes (CPU 80%). Causes go on dashboards.
- **Burn-rate alerts:** page when the error budget is burning fast (e.g. 2% of the monthly budget in 1 hour); ticket when burning slowly.
- Every page must be **actionable**, urgent, and linked to a **runbook**. Noisy alerts get ignored → real incidents missed.

### 6. Audit logs ≠ operational logs
Audit logs record **who did what to which resource, when, from where** for security/compliance (topics 07, 14, 17). They're append-only, retained per policy, access-controlled, and must be complete — not sampled.

### 7. Error tracking & APM
Error trackers (Sentry etc.) group exceptions, show frequency, release, and stack — great for "what broke in this deploy". APM ties traces, metrics, and errors together.

## Example

A dashboard for the checkout service:

| Panel | Type | Why |
|---|---|---|
| Requests/s by route | RED – rate | Traffic shape, sudden drops |
| 5xx rate & % by route | RED – errors | Breakage |
| p50/p95/p99 latency by route | RED – duration | Slowness |
| Payment provider latency + error rate | Dependency | Blame/attribution |
| DB pool in-use / waiting | USE | Saturation |
| Event-loop delay p99 | USE (Node) | CPU blocking |
| Queue depth & oldest message age | Saturation | Worker health |
| Orders/min vs same time last week | Business | Silent failures |
| SLO burn rate | SLO | Paging decision |

## Implementation

Structured logging with request context (pino + AsyncLocalStorage):

```ts
import pino from "pino";
import { AsyncLocalStorage } from "node:async_hooks";
import { randomUUID } from "node:crypto";

export const als = new AsyncLocalStorage<{ requestId: string; userId?: string; tenantId?: string }>();

export const logger = pino({
  redact: { paths: ["req.headers.authorization", "req.headers.cookie", "*.password", "*.token", "*.cardNumber"], censor: "[REDACTED]" },
  mixin: () => als.getStore() ?? {},        // every log line gets requestId/userId/tenantId automatically
});

export function requestContext(req, res, next) {
  const requestId = (req.headers["x-request-id"] as string) || `req_${randomUUID()}`;
  res.setHeader("x-request-id", requestId);
  const started = performance.now();
  als.run({ requestId }, () => {
    res.on("finish", () => logger.info({
      route: req.route?.path, method: req.method, status: res.statusCode,
      durationMs: Math.round(performance.now() - started),
    }, "request completed"));
    next();
  });
}
```

Metrics (prom-client):

```ts
import client from "prom-client";
export const httpDuration = new client.Histogram({
  name: "http_request_duration_seconds",
  help: "HTTP latency",
  labelNames: ["method", "route", "status_class"],          // route TEMPLATE, never raw URL
  buckets: [0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],
});
// in middleware: httpDuration.labels(req.method, req.route?.path ?? "unmatched", `${Math.floor(res.statusCode/100)}xx`).observe(sec)
app.get("/metrics", async (_req, res) => { res.type(client.register.contentType).send(await client.register.metrics()); });
```

Tracing with OpenTelemetry (auto-instrumentation, loaded before the app):

```ts
// tracing.ts — run with: node --import ./dist/tracing.js dist/server.js
import { NodeSDK } from "@opentelemetry/sdk-node";
import { getNodeAutoInstrumentations } from "@opentelemetry/auto-instrumentations-node";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";

new NodeSDK({
  serviceName: "checkout-api",
  traceExporter: new OTLPTraceExporter({ url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT }),
  instrumentations: [getNodeAutoInstrumentations()],   // http, express, pg, redis… spans for free
}).start();
```

Custom span around a business operation:

```ts
import { trace, SpanStatusCode } from "@opentelemetry/api";
const tracer = trace.getTracer("orders");
await tracer.startActiveSpan("payment.charge", async span => {
  span.setAttributes({ "order.id": order.id, "payment.provider": "razorpay" });
  try { return await payments.charge(...); }
  catch (e) { span.recordException(e as Error); span.setStatus({ code: SpanStatusCode.ERROR }); throw e; }
  finally { span.end(); }
});
```

SLO burn-rate alert (Prometheus-style, conceptually):

```yaml
# Page if >2% of a 30-day error budget (SLO 99.5%) burns within 1 hour  → burn rate 14.4
- alert: CheckoutSLOFastBurn
  expr: |
    ( sum(rate(http_requests_total{route="/v1/checkout",status_class="5xx"}[1h]))
    / sum(rate(http_requests_total{route="/v1/checkout"}[1h])) ) > (14.4 * 0.005)
  labels: { severity: page }
  annotations: { runbook: "https://…/runbooks/checkout-errors" }
```

## Common mistakes (where beginners get confused)

1. **Unstructured logs** (`console.log("error!!", e)`) — unsearchable, no context.
2. **No correlation ID** — can't connect a user's complaint to log lines.
3. **Logging secrets/PII** — logs become a breach vector and a compliance problem.
4. **High-cardinality metric labels** (userId, full URL) → metrics backend explodes.
5. **Alerting on causes** (CPU, memory) instead of user-facing symptoms → noise.
6. **Alerts without runbooks or owners.**
7. **Averages on dashboards** instead of percentiles.
8. **Silent fallbacks with no metric** — degraded for weeks, nobody knows (topic 09).
9. **Treating audit logs like debug logs** (sampled, deletable, mutable).
10. **Only instrumenting after an incident.** Instrumentation is part of "done" (topic 19).

## Performance considerations

- Logging is I/O: async/batched loggers (pino) are much cheaper than synchronous `console.log` in hot paths.
- Trace sampling controls overhead and cost; tail-sampling keeps the interesting traces.
- Metrics are cheap per event but cost scales with cardinality.
- Observability spend can rival compute spend at scale — set retention and sampling policies deliberately.

## Real-world applications

- **Your projects:** watch-list item #5 (silent failures) is fundamentally an observability gap — personal-cfo's `except: pass` and TerraSight's silent mock-in-prod would both be caught by a `degraded_mode` metric + warn log (your project-notes index). Sajawat on Cloud Run (your Sajawat project notes) gets Cloud Logging/Trace integration — check whether its logs are structured JSON (Cloud Logging parses them into fields).
- Google's Dapper paper led to Zipkin, Jaeger, and ultimately OpenTelemetry.
- SRE practice (Google) popularised SLOs and error budgets as the bridge between product velocity and reliability.

## Interview insight

- "Logs vs metrics vs traces — when do you use each?"
- "A user says checkout is slow. How do you investigate?" → find their request/trace, inspect spans, compare against p99 dashboards, check dependencies.
- "How do you design alerts?" → symptoms, SLO burn rates, actionable, runbooks.
- "What's cardinality and why does it matter?"
- "Define an SLO for this service" → SLI as good/valid ratio, window, target, budget policy.

## Research insight

- **Sigelman et al., "Dapper, a Large-Scale Distributed Systems Tracing Infrastructure" (Google Technical Report, 2010).**
- **Beyer et al. (eds.), *Site Reliability Engineering* (Google, 2016)** — chapters on monitoring, SLOs, alerting; and *The Site Reliability Workbook* (burn-rate alerting).
- **Majors, Fong-Jones & Miranda, *Observability Engineering* (2022)** — high-cardinality events, "unknown unknowns".
- **Open problems:** automated root-cause analysis across traces/metrics/logs (including LLM-assisted); cost-efficient observability at scale; observability for LLM/agent systems (tracing prompts, tool calls, token costs — directly relevant to your aiagent/personal-cfo work).

## Summary

- **Metrics** say *that*, **traces** say *where*, **logs** say *why*; a shared request/trace ID links them.
- Structured JSON logs with context, redaction, and sensible levels.
- RED for services, USE for resources, business metrics for silent failures; keep cardinality low.
- OpenTelemetry for tracing with context propagation across HTTP and queues.
- SLIs/SLOs/error budgets set reliability targets; alert on SLO burn with runbooks.
- Audit logs are a separate, complete, immutable record.

## Quiz

1. Which pillar would you use to answer: (a) "Is checkout error rate up?" (b) "Why did *this* request take 9 s?" (c) "What exception did order ord_71c hit?"
   <details><summary>Hint</summary>One each.</details>
2. Why is `http_requests_total{userId="…"}` a bad idea? Where should userId go instead?
   <details><summary>Hint</summary>How many series would 1 M users create?</details>
3. Your SLO is 99.9% over 30 days. How many minutes of full outage does the error budget allow?
   <details><summary>Hint</summary>30 × 24 × 60 × 0.001.</details>
4. Why alert on "checkout 5xx > SLO burn" rather than "CPU > 80%"?
   <details><summary>Hint</summary>Is high CPU always user-visible? Is every user-visible failure high CPU?</details>
5. How does a trace stay connected when the work moves from an HTTP handler into a queue consumer?
   <details><summary>Hint</summary>The `traceparent` must travel somewhere in the message.</details>

## Challenge

Instrument one of your services (Sajawat API or aiagent): (1) structured logging with request ID via AsyncLocalStorage and redaction; (2) RED metrics with a route-template label; (3) OpenTelemetry tracing to a local Jaeger (`docker run jaegertracing/all-in-one`) including one custom business span; (4) one SLO definition + burn-rate alert rule + a one-page runbook. Then inject a fault (slow DB query) and show you can go from the alert → trace → log line → root cause. Bring screenshots and config.

## Explain it back (Feynman check)

Explain the car dashboard / trip diary / GPS analogy to a 12-year-old. Then walk an interviewer through how you'd answer "my payment failed at 2:14 pm" step by step, naming which pillar answers each step.

## Mastery checklist

- [ ] I can explain logs vs metrics vs traces and pick the right one.
- [ ] I write structured, correlated, redacted logs by default.
- [ ] I instrument RED/USE metrics with safe cardinality.
- [ ] I can set up OpenTelemetry tracing with context propagation.
- [ ] I can define SLIs/SLOs and write burn-rate alerts with runbooks.
- [ ] I know why audit logs differ from operational logs.
- [ ] I've completed the instrumentation challenge end to end.
