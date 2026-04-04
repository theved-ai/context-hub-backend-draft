# Feature Lifecycle — Unique Data Types

What the storage layer must hold to answer all feature lifecycle read patterns without reading source code.

> Read use cases by stage: `feature-lifecycle.md`

| # | Data Type | Used In |
|---|-----------|---------|
| 1 | Repo purpose & responsibilities | Design Review, Development, Incident Debug |
| 2 | Architectural patterns & conventions | Design Review, Development, PR Review |
| 3 | Entry points per feature type | Development, Incident Debug |
| 4 | Data model — fields, types, constraints, indexes | Design Review, Development, PR Review, QA |
| 5 | Soft/hard delete conventions | Development, PR Review |
| 6 | Transaction patterns & consistency guarantees | Development, PR Review |
| 7 | Caching strategy — what is cached, TTL, invalidation | Development, PR Review, Incident Debug |
| 8 | Auth & permission model — roles, checks, trust boundaries | Development, PR Review, QA |
| 9 | Events emitted — name, payload schema, guarantees | Development, PR Review, QA, Incident Debug |
| 10 | Events consumed — source repo, event name, expected payload | Development, PR Review, QA, Incident Debug |
| 11 | APIs consumed — endpoint, request/response schema, auth | Development, Incident Debug |
| 12 | Retry & timeout policies for external calls | Development, Incident Debug |
| 13 | Rate limits on consumed external services | Development, Incident Debug |
| 14 | Error formats — response schema, error codes, log patterns | Development, PR Review, QA, Incident Debug |
| 15 | Background jobs — name, trigger, what they touch, drain requirements | Development, QA, Deployment, Incident Debug |
| 16 | Observability conventions — log format, metrics to emit, tracing | Development, PR Review |
| 17 | SLAs/SLOs — service level objectives and targets | Observability, Incident Debug |
| 18 | Steady-state health — metric normal ranges, alert thresholds, dashboards | Deployment, Observability, Incident Debug |
| 19 | Feature flags & rollout mechanism | Development, Deployment |
| 20 | Local dev setup — how to run locally, mocks for dependencies | Development |
| 21 | Secrets management — which system, how credentials are obtained locally and at runtime | Development, Deployment |
| 22 | Migration conventions — how to write, run, zero-downtime strategy | Development, PR Review, Deployment |
| 23 | Gotchas — non-obvious behaviours, known traps | Development, PR Review, QA, Incident Debug, RCA |
| 24 | Known intermittent behaviours — flaky or probabilistic failure patterns | Incident Debug |
| 25 | External runtime dependencies — services depended on, criticality | Deployment, Incident Debug |
| 26 | Infra resources — queues, buckets, caches, databases owned by this repo | Deployment, Incident Debug |
| 27 | Health check endpoints | Deployment |
| 28 | Configuration surface — env vars required per environment | Deployment |
| 29 | Circuit breaker configuration — what exists, what triggers it | Deployment, Incident Debug |
| 30 | Rollback procedure | Deployment |
| 31 | CI/CD pipeline — steps, gates, pre/post deploy actions | Deployment |
| 32 | Performance characteristics — hot paths, known N+1 risks, benchmarks | PR Review, QA |
| 33 | Test environment constraints — CI vs staging vs prod boundaries | QA, Deployment |
| 34 | Testing conventions — unit/integration/e2e split, frameworks, test data setup | QA, Development |
| 35 | Contract tests — what contract tests exist, schema registry | PR Review, QA |
| 36 | Smoke test checklist | QA, Deployment |
| 37 | Integration contracts — what this repo exposes and what it consumes | Design Review, Development, PR Review, Deployment, Incident Debug |
| 38 | Inter-repo deployment order & dependency direction | Deployment |
| 39 | Shared infra between repos — shared databases, queues, caches | Deployment, Incident Debug |
| 40 | Distributed transaction flows — end-to-end call sequence across repos | Development, Incident Debug |
| 41 | Cross-repo monitoring — end-to-end latency, co-alert services | Observability |
| 42 | Shared libraries — available packages, version this repo uses | Development |
| 43 | Ownership & escalation path | Incident Debug |
| 44 | Known failure modes & runbooks | Incident Debug |
| 45 | Data recovery procedures | Incident Debug |
| 46 | Architectural decision history — decision, alternatives rejected, constraints | RCA |
| 47 | Incident history — previous RCAs and recurring failure classes | RCA |
| 48 | RCA action item history — previous items and whether they were implemented | RCA |
| 49 | Monitoring & alerting gaps — gaps identified from past incidents | RCA |
| 50 | Known tech debt — deferred work that carries failure risk | RCA |
| 51 | In-flight work — active refactors or migrations that could conflict | Design Review, Development |
| 52 | Existing test coverage — areas with strong vs weak coverage | Design Review, QA |
| 53 | Pending design proposals / open RFCs — active design decisions not yet in code | Design Review, Development |
| 54 | Module/file-level code ownership — who owns which subsystem, who reviews which modules | Development, PR Review |
| 55 | Known flaky tests — test areas known to be unreliable in CI, distinct from runtime intermittent behaviours | QA |
