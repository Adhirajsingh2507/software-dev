# 19.04 — Caching

> **Domain:** [19 — Performance Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T11 — Caching section](../deep-dives/T11-performance-and-scalability.md)

## Learning objectives
- Cache deliberately, with correct invalidation and no data leaks.

## Topic map

| Topic | What you must understand |
|---|---|
| **In-Memory Cache** | Per-process LRU; fast but per-instance. |
| **Redis** | Shared cache; data structures; eviction policies; persistence options. |
| **CDN Cache** | Edge caching for static and cacheable dynamic content. |
| **Browser Cache** | Cache-Control, ETags, service workers. |
| **Database Cache** | Buffer pool; materialised views; query caches. |
| **Cache Invalidation** | TTL, explicit delete on write, versioned keys. |
| **TTL** | Freshness vs load trade-off; jitter TTLs to avoid synchronised expiry. |
| **Cache Stampede** | Request coalescing, locks, stale-while-revalidate. |
| **Cache Consistency** | Cache-aside races; write-through; per-tenant keys. |

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **In-Memory Cache** — I can explain it from first principles and apply it.
- [ ] **Redis** — I can explain it from first principles and apply it.
- [ ] **CDN Cache** — I can explain it from first principles and apply it.
- [ ] **Browser Cache** — I can explain it from first principles and apply it.
- [ ] **Database Cache** — I can explain it from first principles and apply it.
- [ ] **Cache Invalidation** — I can explain it from first principles and apply it.
- [ ] **TTL** — I can explain it from first principles and apply it.
- [ ] **Cache Stampede** — I can explain it from first principles and apply it.
- [ ] **Cache Consistency** — I can explain it from first principles and apply it.
