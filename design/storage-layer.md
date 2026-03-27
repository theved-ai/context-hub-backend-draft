# Context Hub — Storage Layer Design

**Layer:** Storage
**Version:** 1.0
**Status:** POC Design

---

## Design Philosophy

Storage is the schema of this system. Get it wrong and you pay the tax on every read and every write forever.

Three constraints define every decision here:

- **LLM reads entire files.** No partial reads. File size = tokens consumed on every access.
- **LLM navigates by structure.** File names, folder names, and headings are the navigation layer. Ambiguity here causes silent wrong reads.
- **LLM writes by instruction.** No schema enforcement at the database level. Schema is enforced via write prompts. Structure must be stable enough that a prompt can target a specific section reliably.

**Workload profile: read-heavy.** Reads happen on every developer session and every cross-repo query. Writes happen only on PR merge and seed. Design for reads. Accept write complexity if it improves read performance.

---

## The Database Analogy

| Traditional DB | Context Hub |
|----------------|-------------|
| Database | Central GitHub repo |
| Table | One repo's context files |
| Row | One feature block |
| Index | INDEX.md |
| Schema | MD file structure + front matter |
| Query language | LLM navigating via headings and paths |
| Read query | Claude reads INDEX.md → jumps to target file |
| Write query | PR hook → diagnosis → targeted section update |

**Key principle:** Storage is denormalised and read-optimised. Cross-repo joins are pre-computed at write time into Integration Contracts. Reads never join — they fetch and stop.

---

## File Structure

```
context-hub/
  CLAUDE.md                     ← LLM navigation instructions
  INDEX.md                      ← entry point for all reads (see adaptive levels)
  context/
    repo-payments/
      INDEX.md                  ← exists only at Level 2+ (see adaptive levels)
      CONTEXT.md                ← overview + integration contracts
      DECISIONS.md              ← append-only ADR log
      features/
        playlist.md             ← exists only at Level 2+
        subscription.md
    repo-auth/
      ...
```

No CHANGELOG file. Git history via GitHub MCP serves that purpose with zero maintenance overhead.

---

## Adaptive Depth Levels

File structure depth grows with repo size. Starts simple. Complexity added only when token thresholds force it. Never over-engineered for current scale.

### Level 1 — Single File
**Condition:** CONTEXT.md under 600 tokens
**Structure:** Everything in CONTEXT.md. No features/ subfolder.
**Read cost:** 2 tool calls — INDEX.md → CONTEXT.md
**Suitable for:** New repos, small microservices

```
repo-payments/
  CONTEXT.md
  DECISIONS.md
```

### Level 2 — Features Directory
**Condition:** CONTEXT.md crosses 600 tokens or repo has more than 6 features
**Structure:** CONTEXT.md holds overview + contracts only. Each feature gets its own file.
**Read cost:** 2 tool calls — INDEX.md → direct feature path (path stored in INDEX.md)
**Suitable for:** Mature microservices

```
repo-payments/
  INDEX.md
  CONTEXT.md
  DECISIONS.md
  features/
    playlist.md
    subscription.md
```

### Level 3 — Domains Directory
**Condition:** Feature count exceeds 20 or clear domain boundaries exist
**Structure:** Root CONTEXT.md is domain index only. Each domain has its own CONTEXT.md + features/.
**Read cost:** 2 tool calls — INDEX.md → direct feature path (depth hidden by flat index)
**Suitable for:** Monoliths, large services

```
repo-monolith/
  INDEX.md
  CONTEXT.md          ← domain index only
  DECISIONS.md
  domains/
    payments/
      CONTEXT.md
      features/
        checkout.md
    auth/
      CONTEXT.md
      features/
        login.md
```

**Critical invariant:** Regardless of depth level, every read is 2 tool calls. INDEX.md always carries direct file paths to the target. Folder depth is a write and organisational concern — never a read concern.

---

## INDEX.md — Adaptive Levels

INDEX.md follows the same adaptive principle as the file structure.

### Single-Level INDEX (default)
**Condition:** Org has fewer than 15 repos and INDEX.md is under 1000 tokens
**Content:** One row per repo with feature list inline

```markdown
| Repo | Purpose | Features | Owner | Depends On |
|------|---------|----------|-------|------------|
| repo-payments | Payment processing | playlist-creation:context/repo-payments/features/playlist.md, subscription:context/repo-payments/features/subscription.md | @alice | repo-auth |
| repo-auth | Authentication | login:context/repo-auth/features/login.md | @bob | — |
```

### Two-Level INDEX
**Condition:** Root INDEX.md crosses 1000 tokens or org exceeds 15 repos
**Root INDEX.md:** Repo-level only. One row per repo. No feature data.
**Per-repo INDEX.md:** Feature-level only. Scoped to that repo.

**Root INDEX.md:**
```markdown
| Repo | Purpose | Owner | Depends On | Repo Index |
|------|---------|-------|------------|------------|
| repo-payments | Payment processing | @alice | repo-auth | context/repo-payments/INDEX.md |
```

**Per-repo INDEX.md:**
```markdown
| Feature | Path | Last Updated |
|---------|------|-------------|
| playlist-creation | features/playlist.md | 2026-03-20 |
| subscription | features/subscription.md | 2026-03-18 |
```

**Migration rules:**

| Migration | Triggered By | Automated? |
|-----------|-------------|------------|
| Single → two-level INDEX | Token threshold | Yes — no external path references change |
| Level 1 → Level 2 CONTEXT | Token threshold | HITL — file paths change |
| Level 2 → Level 3 CONTEXT | Feature count threshold | HITL — structural change, domain boundaries need owner input |
| Two-level → single INDEX (shrink) | Repo count drops below 8 | Yes |

INDEX.md migrations are always automated. CONTEXT migrations always require HITL with repo owner because they change file paths that may be referenced externally.

**Migration safety rule:** Always write the new structure first, verify it is complete, then cut over the index. Never rewrite the index before the target files exist.

---

## File Schemas

### CONTEXT.md

```markdown
---
repo: repo-payments
owner: @alice
fallback_owner: @bob
depends_on: [repo-auth, repo-notifications]
depended_on_by: [repo-api-gateway]
level: 2
last_synced_pr: 312
last_updated: 2026-03-20
---

## Overview
[3 sentences max. What it does, what it does NOT do, who owns it.]

## Integration Contracts

### Exposes
- POST /payments/charge — called by repo-api-gateway
- GET /payments/history/:userId — called by repo-dashboard

### Consumes
- repo-auth: POST /validate-user
- repo-notifications: queue payment.completed
```

At Level 1, CONTEXT.md also contains the Features section. At Level 2+, features are extracted to individual files and CONTEXT.md holds overview + contracts only.

The Integration Contracts section is the cross-repo join, pre-computed at write time. Reads never need to open two files to understand how repos connect — each repo's contracts section describes both what it exposes and what it consumes.

### Feature File (features/playlist.md)

```markdown
---
feature: playlist-creation
repo: repo-payments
last_updated: 2026-03-20
last_synced_pr: 312
---

## Playlist Creation
**Entry point:** src/controllers/playlist.controller.ts

**Key files:**
- src/services/playlist.service.ts — business logic, validation
- src/models/playlist.model.ts — schema, indexes
- src/events/playlist.events.ts — events emitted on create/update

**Integrations:**
- repo-auth: /validate-user — called before every create
- repo-notifications: queue.payment.completed — emitted on create

**Gotchas:**
- Playlist names unique per org, not per user. Intentional but confusing.
```

File listing rule: only list a file if a developer who has never seen this repo needs to know it exists to integrate with this feature. Skip utilities, tests, generated files.

### DECISIONS.md

```markdown
## 2026-01-15 — Chose Postgres over MongoDB
Context: Needed relational queries across user/org/playlist hierarchy.
Decision: Postgres.
Rejected: MongoDB — cross-collection queries too painful at scale.
PR: #187
```

Append-only. Never rewritten. One entry per architectural decision. Read only for Q5 (decision archaeology) — never read during normal cross-repo queries.

### CLAUDE.md (root)

Navigation instructions for any LLM entering this repo:

```markdown
# Context Hub Navigation

This repo contains context for all repos in the org.

## How to navigate
1. Always start with INDEX.md
2. For feature queries: INDEX.md gives you the direct file path — fetch it
3. For repo overview: INDEX.md → context/{repo}/CONTEXT.md
4. For decisions: context/{repo}/DECISIONS.md
5. Never read DECISIONS.md unless explicitly asked about why a decision was made
6. Never navigate folder structure manually — always use INDEX.md paths

## What not to read
- Do not read git history unless asked about changelog
- Do not read DECISIONS.md for context queries
- Do not traverse the features/ directory without INDEX.md guidance
```

---

## Read Patterns

| Query | Steps | Tool Calls |
|-------|-------|------------|
| Q1 — Feature lookup | INDEX.md → feature file | 2 |
| Q2 — Repo overview | INDEX.md → CONTEXT.md | 2 |
| Q3 — Cross-repo integration | INDEX.md → both CONTEXT.md files | 3 |
| Q4 — Discovery (which repo?) | INDEX.md only | 1 |
| Q5 — Decision archaeology | INDEX.md → DECISIONS.md | 2 |

Maximum tool calls for any query: 3. This holds regardless of file structure depth because INDEX.md always carries direct paths.

---

## Write Patterns

Every write is two LLM calls separated by deterministic prompt generation.

**LLM Call 1 — Diagnosis**
Input: PR diff + front matter of affected repo's CONTEXT.md
Output: structured JSON identifying affected features, changed contracts, whether overview needs update, new files added

**Deterministic step — Prompt generation**
No LLM. Code generates the write prompt from diagnosis JSON. Targets exact section. Includes schema template.

**LLM Call 2 — Write execution**
Input: current target file + generated write prompt
Output: updated file content
Committed to context hub. INDEX.md updated if new feature added.

**Write scope rules:**
- PR touches existing feature files → update that feature's file only
- PR changes an API endpoint → update Integration Contracts in CONTEXT.md
- PR introduces a new feature → create new feature file + add row to INDEX.md
- PR description under 20 words and touches 3+ files → trigger HITL before write
- Automated PRs (Dependabot, renovate) → skip entirely

**Schema stability rule:** Feature headings are immutable identifiers. The write prompt must never rename an existing feature heading — only add new ones or update content within existing ones. Renaming creates duplicate sections on the next write.

---

## HITL

**Triggered only when:**
- Seed time — always, for initial gap-filling
- PR description too thin to infer architectural intent
- CONTEXT.md token threshold crossed — structural migration needed
- Domain boundaries need to be defined (Level 2 → Level 3)

**Never triggered for:**
- New developer onboarding — they are consumers, not maintainers
- Automated PRs
- Routine PRs with clear descriptions
- INDEX.md migrations — fully automated

**Owner resolution:**
```
owner (designated at seed time)
  → if unresponsive 48h: fallback_owner
    → if unresponsive 48h: org_owner via Slack channel
```

Owner is designated explicitly at seed time — from CODEOWNERS file if present, otherwise via org owner assignment. Commit count is not used as a proxy for ownership.

**Fallback:** If no response within 48 hours at any level, commit LLM best guess and mark section `[UNVERIFIED — awaiting owner confirmation]`.

---

## What This Design Solves

**Ingestion:** PR hook write prompts are simple because every file has a known schema and every section has a stable address. The diagnosis call knows exactly what to update and where.

**Inference:** Every query resolves in 2-3 tool calls regardless of org size or repo complexity. Token consumption is bounded and predictable. Claude never traverses folder structure — always enters through INDEX.md.

**Scale:** Adding a new repo adds one CONTEXT.md, one DECISIONS.md, and one row to INDEX.md. Navigation complexity does not grow. Structure depth adapts to size automatically within defined thresholds. The system starts simple and earns complexity only when the data forces it.
