# 13 — DevOps, Infrastructure, and Deployment

> **Prerequisites:** Git basics, Linux shell, 10 (tests run in CI), 05 (migrations).
> **Connects to:** 09 (health checks, graceful shutdown, DR), 12 (deploy verification), 07 (secrets, supply chain), 19 (safe release).
>
> **Learning objectives** — after this topic you can:
> 1. Design a CI/CD pipeline that gates on quality and produces immutable, reproducible artifacts.
> 2. Containerise a Node.js service properly (multi-stage, non-root, small, signal-aware).
> 3. Explain networking basics for deployment: DNS, TLS, reverse proxies, load balancers.
> 4. Compare rolling, blue-green, and canary deployments and feature flags; plan rollbacks.
> 5. Run database migrations safely alongside deploys, and validate backups by restoring them.

---

## Goal

Make shipping software **boring**: small changes flow from commit to production automatically, safely, observably, and reversibly — many times a day if needed.

## Why it matters (Motivation)

Code that isn't deployed delivers no value; code deployed unsafely destroys value. Most outages are triggered by **changes** — deploys, config changes, migrations. The DORA research (Forsgren, Humble, Kim — *Accelerate*) found that high-performing teams deploy *more* often *and* have *lower* change failure rates — because small, automated, reversible changes are safer than big, manual, rare ones.

## Intuition

### Explain like I'm 12
Imagine a bakery. If you bake one giant cake once a month and it's burnt, the whole month is ruined. If you bake small batches every hour, taste each one, and only put good ones on the shelf, a burnt batch is a tiny problem. CI/CD is baking small batches and tasting them automatically.

### Analogy: an airport
- **CI** = security screening: every bag (commit) is checked the same way, automatically.
- **Artifact** = a sealed, labelled container — what's tested is exactly what flies.
- **Staging** = test flight.
- **Canary** = sending one plane on a new route before the whole fleet.
- **Rollback** = the plane can turn around.
- **Infrastructure as Code** = the airport's blueprints, so you can build an identical one elsewhere.

### Mental model: the pipeline
```
 commit ─► CI: lint · typecheck · unit · integration · build image · scan · SBOM
                  │ (fail fast; every step automated)
                  ▼
           immutable artifact  registry/app:sha-3f2a9c1   ← build ONCE, promote the same bytes
                  │
       deploy ─► staging ─► smoke tests ─► prod canary (5%) ─► watch SLOs ─► 100%
                                                   │ bad?
                                                   └──────► automatic rollback
```

### One memorable example
Sajawat has a full CI/CD config — but the CD path has **never actually run** (your Sajawat project notes). That's its biggest launch risk: "the CI config is valid" ≠ "deploys work". The first real deploy shouldn't happen on launch day. A pipeline is only proven by running it end to end — same as a backup is only proven by restoring it.

## Theory

### 1. Development workflow
- **Branching:** trunk-based development (short-lived branches, merge daily, flags for unfinished work) scales better than long-lived GitFlow branches that diverge.
- **Pull requests + code review** (topic 15): small PRs, automated checks must pass, at least one reviewer.
- **CI:** on every push — format/lint, typecheck, tests, build, security scans (dependencies, secrets, container image).
- **Conventional commits / changelogs** help release notes and semantic versioning.

### 2. Build artifacts
- **Immutable & reproducible:** lockfiles (`npm ci`), pinned base images (by digest), tagged by commit SHA.
- **Build once, deploy many:** the same image goes to staging and prod; only **config** differs (12-factor: config in environment).
- **Supply chain:** SBOM, image signing (Sigstore/cosign), provenance (SLSA), pin CI actions by SHA.

### 3. Containers
- **Docker image** = filesystem snapshot + metadata; **container** = an isolated process using Linux namespaces (isolation) and cgroups (resource limits). Not a VM — shares the host kernel.
- Good Node images: multi-stage build, production deps only, non-root user, small base (`node:XX-slim` or distroless), `.dockerignore`, healthcheck, handle `SIGTERM` (PID 1 issue — use `--init` or `tini`, or make Node handle signals).
- **Orchestration:** Kubernetes (pods, deployments, services, ingress, HPA, probes, resource requests/limits) or managed platforms (Cloud Run, ECS, Fly, Vercel) — choose the least ops you can afford.

### 4. Networking essentials
- **DNS:** name → IP; TTLs affect how fast changes propagate (lower them before migrations).
- **TLS:** certificates (Let's Encrypt/ACME, managed certs), HTTPS everywhere, HSTS, renewals automated.
- **Reverse proxy** (Nginx, Envoy, Caddy): TLS termination, compression, body-size limits, routing.
- **Load balancer:** spreads traffic, health checks, connection draining. L4 (TCP) vs L7 (HTTP).
- **Private networking:** DB not on the public internet; security groups/firewall rules; least privilege.

### 5. Infrastructure as Code (IaC)
Terraform/OpenTofu, Pulumi, CloudFormation: infrastructure declared in reviewed, versioned code → reproducible environments, drift detection, disaster recovery by re-applying.

### 6. Environments & config
dev → staging (prod-like) → production. Config via env vars/secret manager, validated at startup (fail fast if missing — e.g. a zod schema for `process.env`). Never branch code on `if (env === "prod")` for behaviour that should be config.

### 7. Deployment strategies

| Strategy | How | Pros | Cons |
|---|---|---|---|
| Recreate | Stop old, start new | Simple | Downtime |
| **Rolling** | Replace instances gradually | No downtime, default on most platforms | Old & new run together; slow rollback |
| **Blue-green** | Two full environments, switch traffic | Instant rollback | 2× resources; DB shared → migrations must be compatible |
| **Canary** | Small % of traffic to new version, watch metrics, expand | Limits blast radius; data-driven | Needs good metrics/automation |
| **Feature flags** | Deploy code dark; enable per user/tenant/% | Decouples deploy from release; instant kill switch | Flag debt; test combinations |

**Key insight:** during rolling/canary/blue-green, **old and new code run simultaneously against the same database** → migrations must be backward compatible (expand/contract, topic 05).

### 8. Rollbacks
- Rolling back code is easy only if the **database is compatible** with the previous version.
- Prefer **roll forward** for data-changing migrations; keep code rollbacks one click/command.
- Automated rollback on SLO regression during canary.

### 9. Backups and DR
Automated backups + PITR; cross-region copies for critical data; **scheduled restore drills** measuring actual RTO; runbooks. "A backup that has never been tested is not a dependable recovery strategy."

### 10. DORA metrics
Deployment frequency · lead time for changes · change failure rate · time to restore service. Measure them; improve them.

## Example

Releasing "new checkout pricing" safely:
1. PR: migration adds nullable `pricing_version` column (expand) + code behind flag `new-pricing` (off). CI green → merge → auto-deploy to staging → smoke tests → prod rolling deploy. **Nothing user-visible changed.**
2. Enable flag for internal staff tenant. Watch dashboards.
3. Enable for 5% of tenants (canary-by-flag). Compare checkout error rate and conversion vs control.
4. Ramp 25% → 100% over two days.
5. Remove old code path and flag; contract migration later.
Rollback at any point = flip the flag (seconds), not redeploy (minutes).

## Implementation

Production Dockerfile for a TypeScript service:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM deps AS build
COPY tsconfig.json ./
COPY src ./src
RUN npm run build && npm prune --omit=dev

FROM node:22-slim AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --chown=node:node package.json ./
USER node                                   # never run as root
EXPOSE 8080
CMD ["node", "--enable-source-maps", "dist/server.js"]   # exec form → Node gets SIGTERM directly
```
(Pin the base image by digest in real pipelines; add `HEALTHCHECK` if the platform doesn't probe.)

Validated config at startup:

```ts
import { z } from "zod";
const Env = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]),
  PORT: z.coerce.number().default(8080),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),                    // fail fast; no hardcoded fallback
  ALLOWED_ORIGINS: z.string().transform(s => s.split(",")),
});
export const env = Env.parse(process.env);          // crash at boot, not at first request
```

GitHub Actions CI (sketch):

```yaml
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: test }
        ports: ["5432:5432"]
        options: --health-cmd pg_isready --health-interval 5s --health-retries 10
    steps:
      - uses: actions/checkout@<pinned-sha>
      - uses: actions/setup-node@<pinned-sha>
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run lint && npm run typecheck
      - run: npm test
        env: { DATABASE_URL: postgres://postgres:test@localhost:5432/postgres }
      - run: npm audit --audit-level=high
  image:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<pinned-sha>
      - run: docker build -t $REGISTRY/app:${{ github.sha }} .
      # scan image, push, sign; CD then deploys THIS tag to staging, then prod
```

Migration in the pipeline: run migrations as a **separate step/job before** the new code rolls out, and only backward-compatible ones (expand). Never run migrations from every app instance at startup in parallel without a lock.

## Common mistakes (where beginners get confused)

1. **Building different artifacts per environment** — what you tested isn't what you shipped.
2. **Secrets baked into images** or committed `.env` files.
3. **Running as root** in containers.
4. **`latest` tags** — unreproducible, un-rollbackable.
5. **Breaking migrations during rolling deploys** (drop/rename column while old pods still run).
6. **No graceful shutdown** → dropped requests on every deploy (topic 09).
7. **Manual production changes** ("ClickOps") → drift; nobody can recreate the environment.
8. **Staging nothing like production** (different DB version, no data volume) → false confidence.
9. **A CD pipeline that has never run** (Sajawat) or **a backup never restored**.
10. **Big-bang releases** — weeks of changes in one deploy; impossible to find which change broke things.

## Performance considerations

- Image size affects pull time → cold start and scale-out speed (important on Cloud Run/serverless).
- Container CPU/memory limits: Node must know its memory limit (`--max-old-space-size` or rely on recent Node's cgroup awareness); CPU throttling under limits causes latency spikes.
- CI speed: cache dependencies, parallelise jobs, run only affected packages in monorepos (Turborepo — Sajawat uses it).
- Connection draining and readiness gates prevent latency spikes during deploys.

## Real-world applications

- **Your projects:** Sajawat — Turborepo monorepo, Docker, Cloud Run, full CI/CD, unrun CD (your Sajawat project notes); TerraSight — Dockerised full stack + Vercel monorepo deploy and its deploy/secret model (your TerraSight project notes).
- Large tech companies ship thousands of deploys per day using canaries and flags; the size of each change is small.
- Postmortems of major cloud outages frequently cite a config change or deploy pushed too widely too quickly — the reason staged rollouts exist.

## Interview insight

- "Walk me through your CI/CD pipeline." → stages, gates, artifacts, environments, rollout, rollback.
- "Blue-green vs canary vs rolling?" and "How do you do zero-downtime DB migrations?"
- "How do you roll back a deploy that included a migration?"
- "What's the difference between a container and a VM?" → namespaces/cgroups, shared kernel.
- "How do you manage secrets in deployment?"
- Know DORA metrics.

## Research insight

- **Forsgren, Humble & Kim, *Accelerate* (2018)** and the annual **DORA State of DevOps reports** — empirical link between delivery practices and performance.
- **Humble & Farley, *Continuous Delivery* (2010).**
- **Verma et al., "Large-scale cluster management at Google with Borg" (EuroSys 2015)** — Kubernetes' ancestor.
- **Tang et al., "Holistic Configuration Management at Facebook" (SOSP 2015)** — config changes as a major source of incidents, and how to make them safe.
- **Open problems:** safe automated rollout of *config* (not just code); reproducible builds at scale; supply-chain integrity end to end.

## Summary

- Small, frequent, automated, reversible changes are safer than big rare ones.
- CI gates every commit; build one immutable artifact; promote it through environments; config via env.
- Containers: multi-stage, non-root, small, signal-aware.
- Rolling/blue-green/canary all run old+new together → backward-compatible migrations.
- Feature flags decouple deploy from release.
- Prove pipelines and backups by running them.

## Quiz

1. Why must migrations be backward compatible even in a blue-green deploy?
   <details><summary>Hint</summary>How many databases are there?</details>
2. What does "build once, deploy many" protect against?
   <details><summary>Hint</summary>Two builds of the same commit on different days.</details>
3. Your container ignores `SIGTERM` and is killed after 30 s on every deploy. Two likely causes?
   <details><summary>Hint</summary>Shell-form `CMD`; no signal handler.</details>
4. Feature flag vs canary deploy — what does each control, and when would you use both?
   <details><summary>Hint</summary>One routes traffic to *versions*; one toggles *behaviour* inside a version.</details>
5. Which DORA metric would a weekly 3-hour manual release process hurt most, and why?
   <details><summary>Hint</summary>There are two strong answers.</details>

## Challenge

**Retire Sajawat's #1 launch risk.** Run its CD pipeline end to end against a throwaway GCP project (or a local equivalent): build → push → deploy to a staging Cloud Run service → run a smoke test → roll back to the previous revision. Then add: config validation at startup, a backward-compatible migration step, and a restore drill of the database backup with measured restore time. Write a one-page runbook "How to deploy and roll back". Bring the pipeline run logs, runbook, and measured RTO.

## Explain it back (Feynman check)

Explain the small-batches bakery to a 12-year-old. Then explain to an interviewer why deploying more often *reduces* risk, and why "the CI config is valid" doesn't mean deploys work.

## Mastery checklist

- [ ] I can design a CI/CD pipeline with gates and immutable artifacts.
- [ ] I can write a production-grade multi-stage Dockerfile and explain each line.
- [ ] I understand DNS, TLS, reverse proxies and load balancers well enough to debug them.
- [ ] I can compare rolling/blue-green/canary/flags and plan rollbacks.
- [ ] I can run migrations safely alongside rolling deploys.
- [ ] I've run a real deploy + rollback + restore drill.
