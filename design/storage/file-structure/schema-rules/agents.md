# Schema Rules — agents.md

One file. Root of the context-hub repo.
Write mode: Write-once at seeding. Replace only if storage layer structure changes.
Read intent: Cold-start orientation — what this system contains and how to navigate it.
No front matter. No prose outside field values. Dense, machine-navigable.

---

## Structure

```
## What This Is
## Scope Boundary
## File Types
## Navigation Patterns
## Slug Conventions
## Adaptive Depth
```

---

## `## What This Is`

**Format:** 2–3 sentences only.

Covers:
- What the context hub is
- What repos it tracks
- How it is kept current

No architecture details, no implementation details. This section answers "what am I reading?" for a cold-start agent.

---

## `## Scope Boundary`

**Format:** bullet list

Explicit statement of what this system does NOT contain. Each bullet names the absent data type and, where applicable, where to find it instead.

- {Absent data} — {where to find it, if applicable}

Required entries:
- Source code
- Live PR state and open review threads
- Real-time metrics and alert state
- Runtime logs
- Secrets and credentials

Omit "where to find it" if there is no tracked alternative.

---

## `## File Types`

**Format:** table

One row per file type. Covers every file type that exists in the storage layer.

| File | Read Intent | When to Fetch |
|------|-------------|---------------|
| `agents.md` | | |
| `INDEX.md` | | |
| `{repo}/overview.md` | | |
| `{repo}/operations.md` | | |
| `{repo}/decisions.md` | | |
| `{repo}/features/{feature}.md` | | |

**`Read Intent`:** one sentence — the single question this file answers. Must match the read intent defined in the schema rules for that file type.

**`When to Fetch`:** the triggering query type that makes this file the right target — e.g. "When you need to understand repo architecture" or "When you need to know why a design decision was made".

---

## `## Navigation Patterns`

**Format:** table

Maps query types to fetch sequences. Covers every distinct read pattern an agent will encounter.

| Query | Step 1 | Step 2 | Hops |
|-------|--------|--------|------|
| | | | |

Required rows:

| Query | Step 1 | Step 2 | Hops |
|-------|--------|--------|------|
| Which repo handles X? | `INDEX.md` | — | 1 |
| Repo architecture and ownership | `INDEX.md` | `{repo}/overview.md` | 2 |
| Production behavior and runbooks | `INDEX.md` | `{repo}/operations.md` | 2 |
| Why was X built this way? | `INDEX.md` | `{repo}/decisions.md` | 2 |
| How to integrate with a known feature | `INDEX.md` | `{repo}/features/{feature}.md` | 2 |
| Which feature handles X (unknown feature) | `INDEX.md` | Feature Map table or `features.md` pointer | 2 |

`Step 2` is `—` for 1-hop queries.
Do not add rows for hypothetical query types. Only patterns that exist in the current file structure.

---

## `## Slug Conventions`

**Format:** two rule blocks — repo slugs and feature slugs

**Repo slugs:**
- Format: `{org-prefix}-{repo-name}` — e.g. `fc-dream-stream`
- Lowercase, hyphen-separated
- Must match the directory name under the context-hub repo root

**Feature slugs:**
- Format: `{domain}-{action}` or `{resource}-{operation}` — e.g. `playlist-crud`, `auth-token`
- Lowercase, hyphen-separated
- Must match the filename under `{repo}/features/`

---

## `## Adaptive Depth`

**Format:** table

Explains the two Feature Map levels so agents know what to expect when reading `INDEX.md`.

| Level | When It Applies | What to Expect in INDEX.md |
|-------|----------------|---------------------------|
| Level 1 | Default — repo has a small number of features | Inline feature table with `feature`, `description`, `path` columns |
| Level 2 | Adaptive rule fired — feature count exceeded threshold | Single pointer line: `→ context/{repo}/features.md` |

If Level 2 applies: fetch `context/{repo}/features.md` to get the feature list. The hop count increases by 1.

---

## Write Behavior

**Write-once:** Generated at initial context-hub setup. Not updated on PR merges or repo additions.

**Replace trigger:** Storage layer structure change only — new file type added, navigation pattern changed, slug convention updated, or adaptive depth rules changed.

This file describes the system, not the repos in it. Repo additions and removals update `INDEX.md`, not `agents.md`.

---

## Quality Constraints

- **No prose.** Tables and short bullet lists only. No narrative paragraphs.
- **Scope Boundary is explicit.** Do not rely on agents inferring what is absent — state it directly.
- **Navigation Patterns table is exhaustive.** Every query pattern an agent will encounter must have a row. Missing rows force agents to guess.
- **File Types Read Intent must match schema rules.** If a schema rule file changes a file's read intent, this table must be updated in the same operation.
- **No repo-specific content.** This file describes the structure, not any individual repo. Repo names, feature names, and slugs must not appear here except as `{placeholder}` examples.
