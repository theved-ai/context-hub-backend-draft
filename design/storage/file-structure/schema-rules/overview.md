# Schema Rules — overview.md

One file per repo. Replace-mode write.
Most critical sections are placed first (primacy principle — Lost in the Middle research).
All multi-field structured data uses tables. Prose only where narrative is required.
Max heading depth: H2 sections, H3 subsections where needed.

---

## Front Matter

```yaml
---
repo: {repo-slug}
name: {Human Readable Name}
type: {backend-service | frontend | library | infra | data-pipeline | monolith}
language: {primary language}
status: {active | maintenance-only | deprecated | experimental}
maturity: {experimental | beta | GA}
owner: {team-slug}
---
```

7 fields. Machine-readable identity. Always at position 0.
`status` = lifecycle state (is it maintained?). `maturity` = release readiness (is it stable?). They are orthogonal — a `GA` service can be `maintenance-only`.
`last_updated` is omitted — git commit history on the file is the authoritative audit timestamp.

---

## `## Purpose`

**Format:** prose + structured not-responsibilities list

**What it does:** 2–4 sentences. What this repo is responsible for.

**What it does not do:**
- {Capability} — {who owns it or why it is out of scope}
- {Capability} — {who owns it or why it is out of scope}

> Seeding note: "What it does not do" is NOT free-form HITL. The seeding pipeline
> derives targeted yes/no boundary questions from the repo type and purpose, then
> presents them to the owner. "No" answers populate this list with a reason or
> owner reference. Entries are written as one-liners so an agent can immediately
> route elsewhere.

---

## `## Glossary`

**Format:** table

Domain-specific terms a newcomer or agent must understand before reading the rest of the file. Includes: domain nouns, internal abbreviations, and terms that mean something different in this codebase than they do generally.

| Term | Definition |
|------|-----------|
| | |

Omit this section if no domain-specific vocabulary exists.

---

## `## Tech Stack`

**Format:** table

Build-time dependencies only — languages, frameworks, libraries.
Infrastructure (databases, queues, caches) belongs in `## Infrastructure`, not here.
The dividing line: does it appear in the dependency file (go.mod, package.json, requirements.txt)?
If yes → Tech Stack. If it runs over a network in production → Infrastructure.

| Layer | Technology | Version | Notes |
|-------|-----------|---------|-------|
| Language | | | |
| Framework | | | |
| ORM / DB client | | | |
| Test framework | | | |
| Key libraries | | | |

---

## `## Architecture`

**Format:** module map as table + explicit conventions as bullet list

This section is read by agents on every code generation task. It must be precise enough
to constrain output — not just descriptive.

### Module Map

| Module | Responsibility | Entry Point | Pattern / Rule |
|--------|---------------|-------------|----------------|
| | | | |

### Conventions

Written as explicit constraints, not descriptions. An agent must be able to follow
these as rules when writing new code.

```
- {Rule: what must happen}
- {Rule: what must not happen}
- {Rule: where X goes, where X must not go}
```

Examples of well-formed conventions:
- New endpoints go in api/ — handlers must not call store/ directly
- All DB access goes through store/ interfaces — no raw queries elsewhere
- Service layer owns transactions — store methods must not open transactions
- Error types defined in errors.go — never return raw DB errors to callers
- Context must be the first argument on every exported function

### Data Flows

Key request/data paths through the repo. One row per distinct flow. Read by agents when understanding how data moves before writing code that touches a hot path.

| Flow | Entry | Steps | Exit |
|------|-------|-------|------|
| | | | |

`Steps`: comma-separated list of module hops (e.g. `api → service → store → db`).

### Org Conventions

Standards that originate outside this repo and apply here. An agent must apply these when generating code for any repo in the org.

```
- {Org-level rule}
```

Omit this section if no org-level conventions have been defined.

---

## `## Ownership`

**Format:** table

| Role | Owner | Channel | Escalation |
|------|-------|---------|-----------|
| Primary | | | |
| On-call | | | |
| Fallback | | | |

---

## `## Module Ownership`

**Format:** table — written on CODEOWNERS update signal, derived directly from CODEOWNERS file.

| Path | Owner Team | Reviewers |
|------|-----------|-----------|
| | | |

---

## `## Development Setup`

**Format:** prerequisites table + numbered steps

Prerequisites:

| Tool | Version | Install |
|------|---------|---------|
| | | |

Steps:
1. {step}
2. {step}

---

## `## Build & Deploy`

**Format:** CI/CD gates table + numbered deployment steps + numbered rollback steps

CI/CD gates:

| Step | Tool | Gate Condition |
|------|------|---------------|
| | | |

Deployment process:
1. {step}

Rollback procedure:
1. {step}

Migration conventions:
- {Rule: how migrations are named, structured, or applied}
- {Rule: zero-downtime strategy if applicable}

Secrets management:

| Secret | Source | How to obtain locally | How to obtain at runtime |
|--------|--------|----------------------|--------------------------|
| | | | |

Feature flags:

| Flag | Default | Rollout mechanism | Owner |
|------|---------|------------------|-------|
| | | | |

Omit Secrets or Feature flags tables if none exist.

---

## `## Infrastructure`

**Format:** two tables — owned resources and shared resources

Runtime resources only. Nothing that lives in a dependency file belongs here.

Owned:

| Resource | Type | Purpose |
|----------|------|---------|
| | | |

Shared with other repos:

| Resource | Type | Shared With | Notes |
|----------|------|------------|-------|
| | | | |

---

## `## Dependencies`

**Format:** two tables — upstream and downstream

Repos this depends on:

| Repo | Criticality | Purpose | Failure Impact |
|------|------------|---------|---------------|
| | | | |

Repos that depend on this:

| Repo | Contract Used |
|------|--------------|
| | |

Inter-repo deployment order:
- {This repo must deploy before: repo-x, repo-y}
- {This repo must deploy after: repo-a}

Omit if no deployment ordering constraints exist.

---

## `## Release`

**Format:** table

| Current Version | Released | Rollback Target | Rollback Command |
|----------------|----------|----------------|-----------------|
| | | | |

---

## Write Triggers

| Signal | Sections updated |
|--------|-----------------|
| PR merge | Purpose (if scope changed), Tech Stack, Architecture, Development Setup, Build & Deploy, Infrastructure, Dependencies, Release |
| Tag created | Release |
| CODEOWNERS update | Module Ownership |

