# Outside Lifecycle — Unique Data Types

What the storage layer must hold to answer all outside-lifecycle read patterns without reading source code.

> Read use cases by category: `outside-lifecycle.md`

| # | Data Type | Used In |
|---|-----------|---------|
| 1 | Repo purpose & responsibilities — what it does and explicitly does not do | Developer Onboarding, Cross-Team Communication, Migration Planning |
| 2 | Tech stack — languages, frameworks, key libraries | Developer Onboarding |
| 3 | Domain glossary — domain-specific terms and concepts a newcomer must understand | Developer Onboarding, PM PRD Review, Cross-Team Communication |
| 4 | Architectural patterns & conventions | Developer Onboarding, PM PRD Review |
| 5 | Key data flows through the repo | Developer Onboarding, Cross-Team Communication |
| 6 | Org-level conventions — standards that span all repos | Developer Onboarding |
| 7 | Team structure — which team owns which repos, key contacts | Developer Onboarding, Dependency Audit, Cross-Team Communication |
| 8 | Local dev setup — how to run locally, mocks for dependencies | Developer Onboarding |
| 9 | Exposed APIs — endpoint, method, request/response schema, auth required, rate limits | API Consumer Onboarding, Impact Analysis, Migration Planning |
| 10 | API versioning & deprecation status — live versions, deprecated endpoints, migration paths | API Consumer Onboarding, Impact Analysis, Migration Planning |
| 11 | Auth model for consumers — OAuth, API key, JWT, exact auth flow steps | API Consumer Onboarding |
| 12 | SLA commitments to dependents — uptime, latency, error rate targets | API Consumer Onboarding, Dependency Audit, Impact Analysis, Cross-Team Communication |
| 13 | Client SDKs & libraries available for consuming this repo's APIs | API Consumer Onboarding |
| 14 | Sandbox/test environment details for external consumers | API Consumer Onboarding |
| 15 | Webhook events — events consumers can subscribe to, payload schema | API Consumer Onboarding |
| 16 | Gotchas for external consumers | API Consumer Onboarding |
| 17 | Existing feature inventory — what is already built | PM PRD Review |
| 18 | Constraints & limitations affecting feasibility | PM PRD Review |
| 19 | Compliance constraints — regulatory requirements that affect PRD scope | PM PRD Review, Security Audit |
| 20 | Performance ceiling — known throughput or latency limits | PM PRD Review, Impact Analysis |
| 21 | Planned in-flight work — upcoming work a PRD could leverage or conflict with | PM PRD Review |
| 22 | Integration contracts — what this repo exposes and what it consumes | PM PRD Review, Impact Analysis, Cross-Team Communication, Migration Planning |
| 23 | Consumer registry — who actively depends on this repo and what contracts they use | Impact Analysis, Migration Planning, Cross-Team Communication |
| 24 | SLA dependency chains — which repos' SLAs depend on this repo's SLA | Impact Analysis, Dependency Audit |
| 25 | Cache topology — what is cached across repos, invalidation dependencies | Impact Analysis |
| 26 | Shared libraries — which this repo uses and at what version | Shared Library Impact |
| 27 | Shared library deprecation & breaking change policy | Shared Library Impact |
| 28 | Org dependency graph — full graph of all repo dependencies | Dependency Audit |
| 29 | Repo lifecycle status — active / maintenance-only / deprecated / sunset-planned | Dependency Audit, Migration Planning |
| 30 | Ownership & fallback owner per repo | Dependency Audit, Cross-Team Communication |
| 31 | External services shared across multiple repos | Dependency Audit, Impact Analysis |
| 32 | Team communication channels — preferred channel for integration questions, support process | Cross-Team Communication, Developer Onboarding |
| 33 | Recent and upcoming breaking changes — changelog for external consumers | Cross-Team Communication, API Consumer Onboarding |
| 34 | Deprecation notice period — expected notice to consumers before breaking changes | Cross-Team Communication, Migration Planning |
| 35 | PII & sensitive data inventory — what data is handled, classification level | Security Audit |
| 36 | Data retention policies — how long data is persisted | Security Audit |
| 37 | Encryption — at rest and in transit | Security Audit |
| 38 | Compliance frameworks — SOC2, GDPR, HIPAA, PCI, what applies | Security Audit, PM PRD Review |
| 39 | Audit logging — what sensitive operations are logged | Security Audit |
| 40 | Data residency requirements — where data must and must not be stored | Security Audit |
| 41 | Data lineage across repos — how PII flows across repo boundaries | Security Audit |
| 42 | Network security policies — mTLS, service mesh rules for inter-repo communication | Security Audit |
| 43 | Background jobs & async work — name, trigger, what data they touch | Migration Planning |
| 44 | Infra resources owned — queues, buckets, caches, databases | Migration Planning, Dependency Audit |
| 45 | Shared infra between repos | Migration Planning, Impact Analysis |
| 46 | Decommission checklist — what must happen to safely retire this repo | Migration Planning |
| 47 | Rollback plan for migration — how to abort a cutover midway | Migration Planning |
| 48 | Module/file-level code ownership — who owns which subsystem, who to ask for help on a specific module | Developer Onboarding |
| 49 | Pending design proposals / open RFCs — active design decisions that a PRD could conflict with | PM PRD Review |
| 50 | Service maturity / stability tier — experimental / beta / GA (production-stable) | Dependency Audit, Developer Onboarding |
