# 20 — The Complete Senior Software Engineering Knowledge Map

> **Prerequisites:** none — this is the map. Revisit it monthly to self-assess.
> **Connects to:** every topic folder; [`../README.md`](../README.md) for the study order.
>
> **Learning objectives** — after this topic you can:
> 1. Describe the 15 domains of senior engineering and how they depend on each other.
> 2. Self-assess your level in each domain honestly using concrete evidence.
> 3. Build a personal, prioritised learning plan from the gaps.

---

## Goal

See the **whole territory** — what a senior engineer knows, how the pieces connect, and where you currently stand — so your learning is deliberate rather than random.

## Why it matters (Motivation)

Learning without a map leads to two failure modes: going very deep in one comfortable area (e.g. only ML, only frontend) while having dangerous gaps elsewhere (security, data integrity), or skimming everything and mastering nothing. Seniority is **T-shaped**: broad competence across all domains, real depth in a few. The map makes the breadth visible and the gaps undeniable.

## Intuition

### Explain like I'm 12
If you're exploring a big theme park, a map shows you all the areas, which paths connect them, and a "you are here" dot. Without it, you ride the same roller coaster ten times and miss half the park.

### Analogy: a doctor's training
Every doctor learns anatomy, physiology, pharmacology, and diagnosis broadly — then specialises (cardiology, neurology). A cardiologist who never learned pharmacology is dangerous. A senior engineer who specialised in ML but never learned transactions or authorization is dangerous in the same way.

### Mental model: dependency layers
```
                     ┌──────────────────────── 15 Engineering leadership ─────────────────────┐
                     │      13 Enterprise engineering        14 Governance (privacy, docs)    │
   SYSTEM QUALITIES  │  5 Security · 7 Reliability · 9 Performance · 11 Observability · 8 Testing │
   BUILDING SYSTEMS  │  2 Architecture · 3 Backend · 4 Databases · 6 Distributed · 12 Frontend │
   DELIVERY          │                 10 DevOps (CI/CD, containers, cloud)                   │
   FOUNDATION        └──────────── 1 Programming fundamentals (DS&A, memory, concurrency) ─────┘
                       + Linux, networking, OS internals underneath everything
```
Higher layers depend on lower ones: you can't reason about reliability without understanding networks and concurrency; you can't lead technical decisions without the layers below.

### One memorable example
"Why is checkout slow on Black Friday?" touches *every* layer: data structures (an O(n²) cart merge), databases (missing index, lock contention), distributed systems (payment provider retries), performance (p99 tail, Little's Law), observability (finding it), DevOps (scaling, deploy freeze), reliability (load shedding), and leadership (incident command). That's why breadth matters.

## Theory

### The 15 domains, mapped to these notes

| # | Domain | Important topics | Where in these notes | Your evidence so far (from your projects) |
|---|---|---|---|---|
| 1 | Programming fundamentals | DS&A, memory, concurrency | 08; external DS&A study | track_project threading/queues |
| 2 | Software architecture | SOLID, DDD, patterns, modular systems | 04, 15 | Seams/DI in 4 projects; Sajawat modular monolith |
| 3 | Backend engineering | APIs, validation, auth, business logic | 01, 03, 06 | aiagent (Fastify/zod), Sajawat (Express 5) |
| 4 | Database engineering | SQL, indexes, transactions, consistency, migrations | 05, 08 | SQLite, Supabase, Mongo — **Postgres transactions/isolation: gap** |
| 5 | Security | OWASP, threat modelling, access control, encryption | 07 | Sajawat strong; track_project bugs open |
| 6 | Distributed systems | Queues, events, retries, idempotency, consistency | 06, 09, 16 | aiagent dedup/idempotency |
| 7 | Reliability | Fault tolerance, degradation, DR | 09 | Fallbacks (but silent) |
| 8 | Testing | Unit → E2E, load, security, contract | 10 | aiagent 41 tests; TerraSight sweeps |
| 9 | Performance | Profiling, caching, query optimisation, scaling | 11 | Cost-aware routing; **load testing: gap** |
| 10 | DevOps | CI/CD, Docker, cloud, IaC, deployment | 13 | Docker, Cloud Run, Vercel; **unrun CD** |
| 11 | Observability | Logs, metrics, traces, SLOs, alerting | 12 | **Gap** — little instrumentation seen |
| 12 | Frontend engineering | State, accessibility, browser security, performance | (17 a11y; 07 XSS/CSRF) — needs its own track later | Next.js, Three.js |
| 13 | Enterprise engineering | Multi-tenancy, SSO, audit, workflows | 17 | aiagent multi-tenant |
| 14 | Governance | Privacy, compliance, data lifecycle, docs | 14, 15 | Strong docs habit |
| 15 | Engineering leadership | Reviews, decisions, estimation, incidents | 15, 19 | TerraSight team process |

*(The "evidence" column is a starting hypothesis from your project notes in your project notes (private). Verify it — and correct it — in the self-assessment.)*

### Proficiency levels (use for self-assessment)
1. **Aware** — I know the term and why it matters.
2. **Guided** — I can apply it with references/examples.
3. **Independent** — I apply it correctly unprompted in my own work.
4. **Expert** — I can teach it, spot subtle misuse in reviews, and choose between alternatives under constraints.

**Evidence rule:** a level only counts with evidence — code you wrote, a review you gave, an incident you handled, a challenge completed. "I read about it" = level 1.

### T-shape target (for your stated goals)
- **Breadth (level 3 across all 15):** expected of a senior engineer.
- **Depth (level 4) in:** databases & distributed systems (backend/infra goal), performance & Linux internals (systems goal), and AI systems engineering (ML goal: serving, evaluation, cost, determinism boundary — your strongest existing instinct).

### How the domains connect (examples)
- Idempotency: API design (6) ↔ distributed systems (6) ↔ databases (unique constraints) ↔ reliability (safe retries).
- Tenant isolation: security (5) ↔ databases (RLS) ↔ enterprise (13) ↔ performance (index design) ↔ observability (tenant labels in logs, not metrics).
- Feature flags: DevOps (10) ↔ reliability (kill switches) ↔ enterprise (per-tenant entitlements) ↔ maintainability (flag debt).

### What's *not* in this map (but you'll need)
Linux & OS internals, computer networking (TCP, TLS, HTTP/2/3), DS&A for interviews, and the AI/ML stack from your CLAUDE.md path (linear algebra → … → agents). Treat them as parallel tracks.

## Example

A filled self-assessment row:

> **4. Database engineering — current level: 2 (Guided).**
> Evidence: used SQLite in aiagent, Supabase in TerraSight, Mongo in Sajawat; never chosen an isolation level deliberately; never written a `FOR UPDATE`; never read an `EXPLAIN ANALYZE` on a real slow query.
> Target: 4 within 6 months. Next actions: topic 05 challenge (ticketing schema), topic 08 flash-sale challenge, topic 11 5 M-row challenge.

## Implementation

Create `self-assessment.md` next to this file (your own, updated monthly):

```markdown
# Self-assessment — <month year>
| # | Domain | Level (1–4) | Evidence (links) | Target | Next action |
|---|---|---|---|---|---|
| 1 | Programming fundamentals | | | | |
| … | … | | | | |
## Biggest gap this month:
## Strongest area and how I'll deepen it:
## Change since last month:
```

Turn the top 3 gaps into the next month's challenges from the topic folders.

## Common mistakes (where beginners get confused)

1. **Rating yourself by familiarity, not evidence.**
2. **Going deep only where it's comfortable/fun.**
3. **Treating the map as a syllabus to "finish".** It's a territory you keep returning to with more depth.
4. **Ignoring "soft" domains** (14, 15) — they gate senior promotions as much as technical depth does.
5. **Learning domains in isolation** — the value is in the connections.

## Performance considerations

Learning throughput: apply **spaced repetition** (revisit quizzes at 1 day, 1 week, 1 month), **interleaving** (mix domains in a week rather than one block for a month), and **retrieval practice** (quizzes and explain-it-back before rereading). Building real things with the challenges is the highest-yield activity; reading alone has the lowest retention.

## Real-world applications

- Engineering career ladders at many companies (published examples exist from several tech firms) describe seniority in terms of scope, autonomy, and breadth — this map is the technical substrate of those ladders.
- Your own projects already span most domains — your your project notes (private) are a ready-made evidence base.

## Interview insight

Senior interview loops sample across this map: coding (1), system design (2, 4, 6, 7, 9), domain deep-dives (whatever you claim depth in), behavioural (15). Interviewers probe *depth where you claim it* and *breadth everywhere*. Know your T-shape and steer conversations toward your depth.

## Research insight

- **SWEBOK v4 (IEEE Computer Society, 2024)** — the Software Engineering Body of Knowledge; the formal version of this map.
- **ACM/IEEE Computing Curricula** — how academia structures the field.
- **Ericsson et al., "The Role of Deliberate Practice in the Acquisition of Expert Performance" (Psychological Review 1993)** — why targeted practice on weaknesses beats repetition of strengths.
- **Dunlosky et al., "Improving Students' Learning With Effective Learning Techniques" (Psychological Science in the Public Interest, 2013)** — evidence for retrieval practice and spaced repetition.

## Summary

- 15 domains, layered on fundamentals; seniority is T-shaped.
- Self-assess with **evidence**, on a 1–4 scale, monthly.
- Convert the top gaps into challenges; revisit with spaced repetition.
- Value lives in the connections between domains.

## Quiz

1. Which three domains does "idempotency" connect, and how?
   <details><summary>Hint</summary>See "How the domains connect".</details>
2. What's the difference between level 2 and level 3, and what evidence proves level 3?
   <details><summary>Hint</summary>"Unprompted, in my own work."</details>
3. Which two domains in your evidence column are your clearest gaps right now?
   <details><summary>Hint</summary>Look for the bold "gap" marks — then check if they're actually right.</details>
4. Why is a T-shape better than uniform depth or narrow depth?
   <details><summary>Hint</summary>Doctor analogy.</details>
5. Name two learning techniques with strong evidence behind them.
   <details><summary>Hint</summary>Dunlosky et al.</details>

## Challenge

Write your first `self-assessment.md` with all 15 rows, levels, and **linked evidence**. Challenge the hypothesis in the evidence column above — where is it wrong? Pick your top 3 gaps, choose one challenge from the relevant topic folders for each, and schedule them over the next 4 weeks. Bring the assessment; I'll probe your claimed levels with questions before accepting them.

## Explain it back (Feynman check)

Explain the theme-park-map idea to a 12-year-old. Then explain to an interviewer what "T-shaped" means for you specifically: which domains are your depth, and why those.

## Mastery checklist

- [ ] I can name all 15 domains and the dependencies between them.
- [ ] I have an evidence-based self-assessment, updated monthly.
- [ ] I know my T-shape target and my top 3 gaps.
- [ ] My study plan uses spaced repetition, interleaving, and building.
