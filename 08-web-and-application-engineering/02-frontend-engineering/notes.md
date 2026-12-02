# 08.02 — Frontend Engineering

> **Domain:** [08 — Web and Application Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Build fast, accessible, secure UIs, and understand the browser as a runtime.

## Topic map

| Topic | What you must understand |
|---|---|
| **JavaScript and TypeScript** | The language of the browser; types for large frontends. |
| **Browser Rendering** | Critical rendering path: HTML → DOM, CSS → CSSOM, layout, paint, composite; reflow costs. |
| **DOM** | Tree API, events (capture/bubble), delegation, Shadow DOM. |
| **Event Loop** | The browser task queue, microtasks, `requestAnimationFrame`; long tasks block input. |
| **State Management** | Local vs global vs server state; React Query/SWR for server cache; avoiding duplicated state. |
| **Accessibility** | Semantic HTML, keyboard navigation, focus management, ARIA only when needed, WCAG 2.2 AA. |
| **Responsive Design** | Mobile-first layouts, fluid grids, container queries, responsive images. |
| **Performance Optimization** | Core Web Vitals (LCP, INP, CLS), code splitting, lazy loading, image optimisation. |
| **Browser Security** | Same-origin policy, CORS, CSP, XSS defences, Trusted Types, Subresource Integrity. |

## Practice
- Run Lighthouse and an axe accessibility audit on one of your Next.js apps; fix the top 3 issues of each.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What does CORS protect — the server or the user?
2. Which Core Web Vital measures responsiveness to input?
3. Why is a `<div onClick>` worse than a `<button>`?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **JavaScript and TypeScript** — I can explain it from first principles and apply it.
- [ ] **Browser Rendering** — I can explain it from first principles and apply it.
- [ ] **DOM** — I can explain it from first principles and apply it.
- [ ] **Event Loop** — I can explain it from first principles and apply it.
- [ ] **State Management** — I can explain it from first principles and apply it.
- [ ] **Accessibility** — I can explain it from first principles and apply it.
- [ ] **Responsive Design** — I can explain it from first principles and apply it.
- [ ] **Performance Optimization** — I can explain it from first principles and apply it.
- [ ] **Browser Security** — I can explain it from first principles and apply it.
