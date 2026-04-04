# Master Data Types — Storage Layer

Complete list of unique data types the storage layer must hold to answer all read patterns across the feature lifecycle and outside-lifecycle categories, without reading source code.

> Sources: `feature-lifecycle-consolidated.md`, `outside-lifecycle-consolidated.md`

---

## A. Repo Identity

| # | Data Type | Source |
|---|-----------|--------|
| 1 | Repo purpose & responsibilities — what it does and explicitly does not do | FL, OL |
| 2 | Tech stack — languages, frameworks, key libraries | OL |
| 3 | Domain glossary — domain-specific terms a newcomer must understand | OL |
| 4 | Repo lifecycle status & maturity tier — active / maintenance-only / deprecated / sunset-planned + experimental / beta / GA | OL |
| 5 | Existing feature inventory — what features are already built | OL |

---

## B. Architecture & Patterns

| # | Data Type | Source |
|---|-----------|--------|
| 6 | Architectural patterns & conventions — structure, naming, how features are built | FL, OL |
| 7 | Entry points per feature type | FL |
| 8 | Key data flows through the repo | FL, OL |
| 9 | Org-level conventions — standards that span all repos | OL |

---

## C. Data Layer

| # | Data Type | Source |
|---|-----------|--------|
| 10 | Data model — fields, types, constraints, indexes | FL |
| 11 | Soft/hard delete conventions | FL |
| 12 | Transaction patterns & consistency guarantees | FL |
| 13 | Caching strategy — what is cached, TTL, invalidation rules | FL |
| 14 | Cross-repo cache topology — cache invalidation dependencies across repo boundaries | OL |
| 15 | Data retention policies — how long data is persisted | OL |
| 16 | PII & sensitive data inventory — what data is handled, classification level | OL |
| 17 | Data residency requirements — where data must and must not be stored | OL |
| 18 | Data lineage across repos — how sensitive data flows across repo boundaries | OL |

---

## D. Exposed API Surface

| # | Data Type | Source |
|---|-----------|--------|
| 19 | Exposed APIs — endpoint, method, request/response schema, auth required, rate limits | OL |
| 20 | API versioning & deprecation status — live versions, deprecated endpoints, migration paths | OL |
| 21 | Auth model for external consumers — OAuth, API key, JWT, exact auth flow steps | OL |
| 22 | SLA commitments to dependents — uptime, latency, error rate targets promised to consumers | OL |
| 23 | Client SDKs & libraries available for consuming this repo | OL |
| 24 | Sandbox/test environment details for external consumers | OL |
| 25 | Webhook events — events external consumers can subscribe to, payload schema | OL |
| 26 | Consumer registry — who actively depends on this repo and what contracts they use | OL |
| 27 | Deprecation notice period — expected notice before breaking changes | OL |
| 28 | Recent & upcoming breaking changes — changelog for external consumers | OL |

---

## E. Consumed API Surface

| # | Data Type | Source |
|---|-----------|--------|
| 29 | APIs consumed from other repos — endpoint, request/response schema, auth | FL |
| 30 | Retry & timeout policies for external calls | FL |
| 31 | Rate limits on consumed external services | FL |
| 32 | External runtime dependencies — services depended on, criticality, failure impact | FL |

---

## F. Events & Async

| # | Data Type | Source |
|---|-----------|--------|
| 33 | Events emitted — name, payload schema, delivery guarantees | FL |
| 34 | Events consumed — source repo, event name, expected payload schema | FL |
| 35 | Background jobs — name, trigger, what they touch, drain requirements | FL |
| 36 | Distributed transaction flows — end-to-end call sequence across repos for a given use case | FL |

---

## G. Auth, Security & Compliance

| # | Data Type | Source |
|---|-----------|--------|
| 37 | Auth & permission model — internal roles, what each can do, how checks are enforced, trust boundaries | FL |
| 38 | Encryption — at rest and in transit | OL |
| 39 | Compliance frameworks — which apply: SOC2, GDPR, HIPAA, PCI | OL |
| 40 | Compliance constraints — regulatory requirements that affect design and feasibility | OL |
| 41 | Audit logging — what sensitive operations are logged | OL |
| 42 | Network security policies — mTLS, service mesh rules for inter-repo communication | OL |
| 43 | Contract tests — what contract tests exist, schema registry in use | FL |

---

## H. Observability & Reliability

| # | Data Type | Source |
|---|-----------|--------|
| 44 | Observability conventions — log format, what metrics to emit, tracing setup | FL |
| 45 | SLAs/SLOs — internal service level objectives and targets | FL |
| 46 | Steady-state health — metric normal ranges, alert thresholds, dashboards | FL |
| 47 | Error formats — response schema, error codes, log error patterns | FL |
| 48 | Known failure modes & runbooks | FL |
| 49 | Known intermittent behaviours — flaky or probabilistic failure patterns (runtime) | FL |
| 50 | Circuit breaker configuration — what exists, what triggers it | FL |
| 51 | Data recovery procedures | FL |
| 52 | Cross-repo monitoring — expected end-to-end latency, which services to check together | FL |

---

## I. Infrastructure & Deployment

| # | Data Type | Source |
|---|-----------|--------|
| 53 | Infra resources owned — queues, buckets, caches, databases | FL |
| 54 | Shared infra between repos — shared databases, queues, caches | FL |
| 55 | External services shared across multiple repos | OL |
| 56 | Health check endpoints | FL |
| 57 | Configuration surface — env vars required per environment | FL |
| 58 | Secrets management — which system, how credentials are obtained locally and at runtime | FL |
| 59 | Feature flags & rollout mechanism | FL |
| 60 | CI/CD pipeline — steps, gates, pre/post deploy actions | FL |
| 61 | Migration conventions — how to write, run, zero-downtime strategy | FL |
| 62 | Inter-repo deployment order & dependency direction | FL |
| 63 | Rollback procedure — for both deployment failures and migration cutover | FL |
| 64 | Decommission checklist — what must happen to safely retire this repo | OL |

---

## J. Development & Testing

| # | Data Type | Source |
|---|-----------|--------|
| 65 | Local dev setup — how to run locally, mocks for external dependencies | FL, OL |
| 66 | Performance characteristics — hot paths, N+1 risks, benchmarks, known throughput ceiling | FL, OL |
| 67 | Testing conventions — unit/integration/e2e split, frameworks, test data setup | FL |
| 68 | Test environment constraints — what can be tested in CI vs staging vs prod | FL |
| 69 | Smoke test checklist | FL |
| 70 | Existing test coverage — areas with strong vs weak coverage | FL |
| 71 | In-flight work — active refactors or migrations that could conflict | FL, OL |
| 72 | Pending design proposals / open RFCs — active design decisions not yet committed to code | FL, OL |
| 73 | Known flaky tests — test areas known to be unreliable in CI, distinct from runtime intermittent behaviours | FL |

---

## K. Cross-Repo & Org-Level

| # | Data Type | Source |
|---|-----------|--------|
| 74 | Integration contracts — full picture of what this repo exposes and what it consumes | FL, OL |
| 75 | Org dependency graph — full graph of all repo dependencies across the org | OL |
| 76 | Shared libraries — available internal packages, version each repo uses | FL |
| 77 | Shared library deprecation & breaking change policy | OL |
| 78 | SLA dependency chains — cascading SLA obligations across repos | OL |

---

## L. Ownership & Team

| # | Data Type | Source |
|---|-----------|--------|
| 79 | Ownership & escalation path — owner, fallback owner, on-call escalation | FL, OL |
| 80 | Module/file-level code ownership — who owns which subsystem, who reviews which modules (CODEOWNERS) | FL, OL |
| 81 | Team structure — which team owns which repos | OL |
| 82 | Team communication channels — preferred channel for integration questions, support process | OL |

---

## M. Gotchas & Operational Knowledge

| # | Data Type | Source |
|---|-----------|--------|
| 83 | Gotchas — non-obvious behaviours and known traps, both internal and for external consumers | FL, OL |
| 84 | Known tech debt — deferred work that carries failure risk | FL |

---

## N. History & Decisions

| # | Data Type | Source |
|---|-----------|--------|
| 85 | Architectural decision history — decision made, alternatives rejected, constraints that drove it | FL |
| 86 | Incident history — previous RCAs and recurring failure classes | FL |
| 87 | RCA action item history — previous action items and whether they were implemented | FL |
| 88 | Monitoring & alerting gaps — gaps identified from past incidents | FL |

---

## Summary

| Category | Count |
|----------|-------|
| A. Repo Identity | 5 |
| B. Architecture & Patterns | 4 |
| C. Data Layer | 9 |
| D. Exposed API Surface | 10 |
| E. Consumed API Surface | 4 |
| F. Events & Async | 4 |
| G. Auth, Security & Compliance | 7 |
| H. Observability & Reliability | 9 |
| I. Infrastructure & Deployment | 12 |
| J. Development & Testing | 9 |
| K. Cross-Repo & Org-Level | 5 |
| L. Ownership & Team | 4 |
| M. Gotchas & Operational Knowledge | 2 |
| N. History & Decisions | 4 |
| **Total** | **88** |

**FL** = derived from feature lifecycle read patterns
**OL** = derived from outside-lifecycle read patterns
