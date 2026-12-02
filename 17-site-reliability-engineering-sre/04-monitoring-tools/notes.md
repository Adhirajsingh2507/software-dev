# 17.04 — Monitoring Tools

> **Domain:** [17 — Site Reliability Engineering (SRE)](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Run an open-source observability stack end to end.

## Topic map

| Topic | What you must understand |
|---|---|
| **Prometheus** | Pull-based metrics, PromQL, recording and alerting rules, Alertmanager. |
| **Grafana** | Dashboards over many data sources. |
| **OpenSearch** | Open-source search/analytics fork of Elasticsearch; log storage and search. |
| **ELK / OpenSearch Stack** | Elasticsearch/OpenSearch + Logstash/Fluent Bit + Kibana/Dashboards. |
| **Loki** | Label-indexed log aggregation (cheaper than full-text indexing). |
| **Jaeger** | Distributed tracing backend and UI. |
| **Commercial APM Tools** | Datadog, New Relic, Dynatrace, Honeycomb — trade-offs vs self-hosting. |

## Practice
- Stand up Prometheus + Grafana + Loki + Jaeger with Docker Compose and instrument one of your services (see the T12 challenge).

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Prometheus** — I can explain it from first principles and apply it.
- [ ] **Grafana** — I can explain it from first principles and apply it.
- [ ] **OpenSearch** — I can explain it from first principles and apply it.
- [ ] **ELK / OpenSearch Stack** — I can explain it from first principles and apply it.
- [ ] **Loki** — I can explain it from first principles and apply it.
- [ ] **Jaeger** — I can explain it from first principles and apply it.
- [ ] **Commercial APM Tools** — I can explain it from first principles and apply it.
