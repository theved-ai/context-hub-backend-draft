# Storage Layer — Baseline File Structure

Designed for a small / early-stage startup. Adaptive triggers for scaling are noted inline.

---

## Directory Layout

```
context-hub/
├── agents.md
├── INDEX.md
└── {repo-slug}/
    ├── overview.md
    ├── operations.md
    ├── decisions.md
    └── features/
        └── {feature-slug}.md
```

---

## Root-Level Files

### `agents.md`
**Write mode:** Write-once at seeding. Updated only if storage layer structure changes.
**Read intent:** Orientation for a cold-start LLM session — how to navigate the context hub.

Contents:
- What the context hub is and what it covers
- File structure overview — what each file type holds and when to fetch it
- Navigation patterns: query type → file path
- How repo slugs and feature slugs are constructed
- Hop count expectations (1 read vs 2 reads)
- Explicit boundary: what this system does NOT contain (source code, live PR state, real-time metrics)

---

### `INDEX.md`
**Write mode:** Replace on repo added / removed / status changed.
**Read intent:** Discover which repo handles X. Navigate directly to the right file within a known repo.

Contents per repo entry:
- Repo slug, name, one-line description
- Type (backend-service, frontend, library, infra, data-pipeline)
- Primary language
- Lifecycle status (active / maintenance-only / deprecated / experimental)
- Key cross-repo connections (other tracked repos it integrates with)
- Direct links to all files: overview, operations, decisions, and each feature file

---

## Per-Repo Files

### `{repo-slug}/overview.md`
**Write mode:** Replace.
**Write triggers:** PR merge (if architecture, ownership, dependencies, or version section changed), tag created (version section), CODEOWNERS update.
**Read intent:** Understand this repo — what it is, how it's built, who owns it, how to work with it.

Contents:
- Repo purpose and explicit non-responsibilities
- Tech stack: languages, frameworks, key libraries
- Domain glossary
- Lifecycle status and maturity tier
- Architectural patterns and conventions
- Module map and entry points per feature type
- Key data flows
- Org-level conventions that apply to this repo
- Ownership and escalation path
- Module/file-level code ownership (derived from CODEOWNERS)
- Team and communication channels
- Local dev setup
- Build, test, and deployment process
- CI/CD pipeline overview
- Migration conventions
- Secrets management
- Feature flags and rollout mechanism
- Infra resources owned
- Inter-repo deployment order
- Rollback procedure
- Org dependency map: repos this depends on, repos that depend on this
- Shared infra participation
- Latest release version and rollback path

---

### `{repo-slug}/operations.md`
**Write mode:** Replace.
**Write triggers:** PR merge (if observability, SLO, compliance, or runbook content changed). Incident reviews.
**Read intent:** How does this service behave in production?

Contents:
- Observability conventions: log format, metrics to emit, tracing setup
- SLAs and SLOs: targets and current status
- Steady-state health: normal metric ranges, alert thresholds, dashboard links
- Error formats: response schema, error codes, log error patterns
- Known failure modes and runbooks
- Known intermittent behaviours
- Circuit breaker configuration
- Data recovery procedures
- Cross-repo monitoring expectations
- Compliance frameworks that apply (SOC2, GDPR, HIPAA, PCI)
- Compliance constraints affecting design
- Encryption: at rest and in transit
- Audit logging: what sensitive operations are logged
- Network security policies

---

### `{repo-slug}/decisions.md`
**Write mode:** Append-only. Pruned at 18-month lookback window.
**Write triggers:** Every PR merge — ADR extracted if a design decision is detected.
**Read intent:** Why was this built the way it was? What alternatives were rejected?

Contents (per entry):
- Decision title
- Date
- Context: what problem was being solved
- Decision made
- Alternatives rejected and why
- Constraints that drove the decision
- Incident history: RCAs and recurring failure classes
- RCA action item history: what was decided and whether it was implemented
- Monitoring and alerting gaps identified from incidents

---

### `{repo-slug}/features/{feature-slug}.md`
**Write mode:** Replace.
**Write triggers:** PR merge (if files, contracts, or behaviour for this feature changed).
**Read intent:** Everything about one feature — enough to implement against it, integrate with it, or modify it without reading source code.

Contents:
- Feature name and description
- Source files responsible for this feature
- Entry point: route, handler, queue consumer, cron — whichever applies
- API contract: endpoint, method, request/response schema, auth required, rate limits
- Request and response object definitions
- Data model: fields, types, constraints, indexes relevant to this feature
- Soft/hard delete conventions for this feature
- Transaction patterns and consistency guarantees
- Caching strategy: what is cached, TTL, invalidation rules
- Events emitted: name, payload schema, delivery guarantees
- Events consumed: source repo, event name, expected payload schema
- Background jobs owned by this feature
- APIs consumed from other repos to serve this feature
- Retry and timeout policies for external calls
- Auth and permission model: roles, what each can do, how checks are enforced
- Error formats and codes specific to this feature
- Performance characteristics: hot paths, N+1 risks, known throughput ceiling
- Testing conventions for this feature
- Known flaky tests
- Gotchas: non-obvious behaviours and known traps

---

## Hop Count

| Query type | Path | Hops |
|------------|------|------|
| Discover repos / orient | `agents.md` or `INDEX.md` | 1 |
| Understand a repo | `INDEX.md` → `{repo}/overview.md` | 2 |
| Production behavior | `INDEX.md` → `{repo}/operations.md` | 2 |
| Design decisions | `INDEX.md` → `{repo}/decisions.md` | 2 |
| Feature context (known feature) | `INDEX.md` → `{repo}/features/{feature}.md` | 2 |
| Feature discovery + context | `INDEX.md` → `{repo}/overview.md` (feature list) → `{repo}/features/{feature}.md` | 3 |

---

## Adaptive Scaling Triggers

These are not in the baseline. Each trigger is governed by first principles — specifically P1 (token budget) and P4 (hop count = index depth + 1).

| Trigger | Adaptation |
|---------|-----------|
| `INDEX.md` approaches token budget (~40–50 repos) | Introduce domain-level index: `INDEX.md` → `{domain}/INDEX.md` → repo files. Hops increase by 1. |
| `overview.md` approaches token budget | Split ownership or build into separate files based on which section has the highest change frequency |
| `{feature}.md` approaches token budget | Split feature into sub-feature files with a `features/INDEX.md` one level up |
| `decisions.md` approaches token budget | 18-month pruning window enforced at write time |
