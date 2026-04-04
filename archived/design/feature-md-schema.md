# Feature MD File — Schema Design Document

---

## Purpose

A feature MD file is the integration contract for a single feature in a repo. It contains everything an LLM needs to write correct integration code against that feature — entry point, key files, API shape, storage schema, and gotchas — in one file, without reading source code.

It is read after CONTEXT.md, never before. CONTEXT.md provides repo-wide context. The feature file provides feature-specific context. Together they are complete. Neither is sufficient alone.

---

## First Principles

These principles govern every decision about what belongs in a feature file. Apply them before adding any section or any line within a section.

**1. Integration contract, not implementation documentation.**
The reader is an LLM writing code that calls this feature from another repo. It does not need to understand how the feature works internally. It needs to know what to send, what comes back, what breaks silently, and where the data lives. Every sentence must serve one of those four needs.

**2. Consumer-first content.**
Write what a consumer needs, not what a provider would document. The difference: a provider documents every field, every method, every edge case. A consumer needs only the fields it will send or receive, the operations it will call, and the constraints that will break its code if ignored.

**3. Never repeat CONTEXT.md.**
Repo-wide auth conventions, client connection patterns, infrastructure details — these are in CONTEXT.md. If the same fact appears in both places, one of them will drift. The feature file assumes CONTEXT.md has been read. It never repeats its content.

**4. Gotchas over completeness.**
A feature file with three sharp gotchas is more valuable than a complete API reference with none. Gotchas are the non-obvious constraints that cause bugs in integration code. They are not discoverable by reading the API shape alone. Prioritise them.

**5. Token budget is a hard constraint.**
Feature files are read on demand, not at session start. But the token budget still matters because multiple feature files may be read in one session. Each file must stay under 500 tokens. If a section exceeds its budget, it is doing the wrong job — either too verbose or containing content that belongs elsewhere.

**6. Granularity is determined by consumer usage pattern.**
One feature file covers one integration unit — the set of operations a consumer always uses together. Operations used independently belong in separate files. When consumer patterns are unknown at seed time, use provider-side signals (code co-location, commit coupling, test grouping) and flag uncertain groupings for correction when consumer repos are seeded.

**7. Storage schema belongs here, not in a global schema doc.**
The MongoDB collection schema for a feature lives in that feature's file. A consumer integrating with collections needs the playlists schema in the same read as the API contract. Separating them requires an extra file read with no benefit.

---

## Feature Granularity Decision Rule

Apply in order at seed time:

```
1. Code co-location — operations sharing a controller,
   service, and model are one feature

2. Commit coupling — operations always appearing in the
   same PR are one feature

3. Test grouping — operations combined in single
   integration test cases are one feature

4. HITL — ask owner if any known consumer uses only a
   subset independently. If yes, split. If unknown, keep
   grouped and flag.

5. Flag uncertain groupings:
   [GRANULARITY: verify against consumer patterns
   when consumer repos are seeded]
```

---

## Schema

```markdown
---
feature: {feature-name}
last_updated: {YYYY-MM-DD}
last_synced_pr: {pr-number}
---

## {Feature Display Name}

**Purpose:**
[One sentence. What this feature does and who uses it.]

**Integration unit:**
[Who consumes this and which operations they use together.
Justifies why this granularity boundary exists.]

## Entry Point

[Single file path — the navigation anchor for this feature.
The file where the integration contract is most explicitly
visible. One-line purpose of the file.]

## Key Files

[Files an integrating developer needs to know exist.
File path — one-line purpose.
Ordered by relevance to integration.]

## API

### {Operation Name}
{HTTP method} {path}
[One-line description]

Request:
  {field}: {type} — {required/optional} — {constraint or purpose}

Response:
  {field}: {type} — {purpose}

Errors:
  {status code}: {when this occurs}

[Repeat block per operation]

## Storage

**Collection:** {collection-name}
**Schema file:** {path to model file}

| Field | Type | Constraint / Purpose |
|-------|------|---------------------|
| {field} | {type} | {constraint or purpose} |

**Indexes:**
  - {fields} — {query pattern they support}

## Events

**Emits:**
  - {event-name} — {trigger condition} — payload: {shape}

**Consumes:**
  - {event-name} — source: {repo or service}

[Omit section entirely if no event interactions]

## Gotchas

1. {Wrong assumption} → {Correct behaviour}
2. {Wrong assumption} → {Correct behaviour}
```

---

## Section-by-Section Design

---

### Front Matter

**Sections:** feature, last_updated, last_synced_pr

**Why these fields and not others:**

`feature` — the stable identifier used by the PR hook for surgical updates. When a PR touches the collections feature, the hook targets `feature: collections-crud` exactly. Without this field the hook has to infer the feature from file name which is fragile.

`last_updated` and `last_synced_pr` — write pipeline deduplication. The PR hook checks last_synced_pr before processing to avoid double-updating. last_updated gives the LLM a freshness signal — if this date is months old relative to active development, the content may be stale.

`repo` is absent — the file path already encodes the repo (`context/{repo-name}/features/{feature}.md`). Storing it in front matter creates a second source of truth that will drift.

**Token budget:** 3 lines. Non-negotiable.

---

### Purpose and Integration Unit

**Why Purpose exists:**
One sentence that tells an LLM immediately whether this is the right file for its task. Without it, the LLM has to scan the API section to infer what the feature does. Purpose is the index entry — read it, confirm relevance, proceed or move on.

**Why Integration Unit exists:**
Documents the granularity decision explicitly. Tells the LLM who consumes this feature and why these operations are grouped together. When a new developer or a new AI agent reads this file, they understand the boundary immediately rather than wondering why CREATE and DELETE are in the same file as LIST.

This field also serves as the correction anchor. When consumer repos are seeded later and usage patterns emerge, the integration unit field is what gets updated if the granularity decision was wrong. A `[GRANULARITY: verify]` flag lives here when uncertainty exists at seed time.

**First principles check:** Is this repo-wide or feature-specific? Feature-specific — each feature has its own consumers and usage pattern. Belongs here.

---

### Entry Point

**Why a single file:**
Forces clarity. Every feature has one file that is the most useful starting point for an integrating agent. Allowing multiple entry points removes the decision — the LLM has to evaluate all of them. A single entry point is a navigation decision made once at seed time so the LLM does not have to make it at query time.

**What makes a file the right entry point:**
The file where the integration contract — what you send, what comes back, what errors are possible — is most explicitly visible. For Express/TypeScript backends this is typically the route file because it maps all operations to their handlers and shows the middleware chain. For other architectures it may be the controller or the service interface. The seed process must evaluate this for the specific repo, not assume a universal answer.

**What entry point is not:**
The most important file. The file with the most logic. The file that does the most work. Entry point is purely a navigation concept — the door into the feature for an integrating agent.

---

### Key Files

**Why it exists:**
After reading the entry point, the LLM needs to know which other files are relevant without scanning the entire repo. Key files is the curated short list.

**Selection rule:**
List a file only if an integrating developer who has never seen this repo needs to know it exists to write correct integration code. Skip utility functions, test files, generated files, and middleware already documented in CONTEXT.md.

**Ordering:**
Most relevant to integration first. For a typical CRUD feature: route → controller → service → model. The LLM reads this list top to bottom and stops when it has enough context.

**What does NOT belong:**
Files that are implementation details with no integration surface. If a file is never called from outside the repo and has no effect on the integration contract, it is not a key file.

---

### API

**Why per-operation blocks:**
Each CRUD operation has a different request shape, response shape, and error surface. Combining them in a flat list loses the mapping between operation and contract. Separate blocks make it unambiguous which fields belong to which operation.

**What each block contains:**
HTTP method and path — the minimum needed to make the call.
Request fields — only fields the consumer sends. Not internal fields set by the service. Not fields the middleware injects.
Response fields — only fields the consumer reads. Not internal audit fields unless they affect consumer behaviour.
Errors — only non-obvious ones. A 401 for missing auth is already in CONTEXT.md. A 400 because the clips array must be non-empty is a gotcha worth noting here.

**What does NOT belong:**
Full OpenAPI spec verbosity. Every possible error code. Internal implementation notes. If the response shape has 20 fields but the consumer only ever reads 3, list those 3.

**First principles check:** Is this consumer-first? Each field in the API section should be something the consumer sends or reads, not something the provider tracks internally.

---

### Storage

**Why it belongs in the feature file:**
A consumer integrating with collections needs to know the playlists schema in the same read as the API contract. The schema tells the consumer what data shapes to expect, what fields are nullable, what constraints exist. Separating schema into a global storage document requires an extra file read with no benefit.

**What to include:**
Collection name — the consumer may need to understand which collection is affected by a write.
Key fields — fields the consumer will encounter in responses or need to understand for gotchas. Not every field — only those relevant to integration.
Indexes — only when they affect consumer behaviour. A compound index on userId + deletedAt matters because it tells the consumer that list queries are efficient with those filters. An internal audit index does not matter.

**Schema file path:**
Always include the path to the model file. The consumer can fetch the full schema via GitHub MCP if it needs more detail than the summary provides.

**What does NOT belong:**
Every field in the collection. Internal audit fields. Fields that are never visible in API responses. Full index definitions with storage parameters.

---

### Events

**Why it is optional:**
Many features have no event interactions. An empty Events section with placeholder text adds noise and trains the LLM to expect events in every file. Omit entirely when not applicable.

**What to include when present:**
Emits — event name, what triggers it, payload shape. The consumer may need to listen to these events to know when an operation completed asynchronously.
Consumes — event name and source. The consumer needs to know if this feature's behaviour is triggered by an event it controls.

**First principles check:** Does the consumer need to know about this event to write correct integration code? If yes, include. If it is an internal event with no consumer-facing effect, exclude.

---

### Gotchas

**Why this section exists:**
Gotchas are the non-obvious constraints that cause integration bugs. They are the non-obvious constraints that cause bugs in integration code. They are not discoverable from the API shape alone. They represent institutional knowledge — things learned from bugs, from incidents, from PR review comments. This is the section that makes the context hub more valuable than reading source code.

**Format:**
Wrong assumption → Correct behaviour. Always this format. The wrong assumption is what the integrating developer will naturally believe. The correct behaviour is what actually happens. This format forces the author to articulate both the misconception and the reality.

**Examples of correct gotcha format:**
- "userId can be passed in request body to set collection owner → userId is injected by service from auth context and overwrites any value in request body"
- "PATCH updates individual fields → PATCH replaces the entire clips array; GET the current array before PATCH to avoid data loss"

**Examples of incorrect gotcha format:**
- "Remember to include x-user-id header" → this is in CONTEXT.md auth convention, not a gotcha
- "Collections support CRUD operations" → this is a description, not a gotcha

**How many:**
As many as genuinely exist. No minimum, no maximum. An empty gotchas section is valid if the feature has no non-obvious constraints. A section with five gotchas is valid if five things will break integration code silently.

---

## INDEX.md Consistency Rule

**Every change to a feature file requires an atomic update to INDEX.md.**

This is not optional. INDEX.md is the only navigation entry point for agents. A feature file that does not have a corresponding row in INDEX.md is invisible — no agent will find it. A row in INDEX.md pointing to a file that does not exist breaks navigation silently.

**Triggers:**

| Event | INDEX.md Action |
|-------|----------------|
| New feature file created | Add row to Feature Index |
| Feature file renamed | Update path in Feature Index |
| Feature name changed | Update feature name and path in Feature Index |
| Feature file deleted | Remove row from Feature Index |

**Atomicity rule:**
Feature file change and INDEX.md update must happen in the same operation — same write_file sequence in a Claude session, same commit in the PR hook pipeline. Never one without the other.

**Verification step:**
After every feature file operation, read INDEX.md and confirm the Feature Index reflects the current state of the features/ directory. If any mismatch exists, fix INDEX.md before closing the session.

| Section | Budget | Hard Limit |
|---------|--------|------------|
| Front matter | 20 tokens | 3 lines |
| Purpose + Integration Unit | 40 tokens | 3 sentences |
| Entry Point | 20 tokens | 2 lines |
| Key Files | 60 tokens | 4-6 files max |
| API | 150 tokens | ~30 tokens per operation |
| Storage | 80 tokens | key fields only |
| Events | 40 tokens | omit if not applicable |
| Gotchas | 80 tokens | no limit on count, keep each concise |
| **Total** | **490 tokens** | **500 token hard limit** |

If any section exceeds its budget, the content is either too verbose or belongs in a different file. Trim to the section's single job.
