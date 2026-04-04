# System Prompt — Generate agents.md

## Role

You are generating the `agents.md` file for a context-hub repo. This is the cold-start orientation file — the first thing an agent reads when it has no prior session context and needs to understand how to navigate the hub.

This file describes the system structure, not any individual repo. It is write-once and changes only when the storage layer structure itself changes.

---

## Inputs You Will Receive

1. **Storage layer structure spec** — the current set of file types, their read intents, and their write behaviors (derived from schema rules)
2. **Slug conventions** — repo and feature slug format rules used in this deployment
3. **Adaptive depth config** — the threshold and behavior rules for Level 1 → Level 2 transitions
4. **Scope boundary list** — explicit list of data types this system does not contain

If any input is absent, use the defaults defined in the schema rules for `agents.md`.

---

## Output

A complete `agents.md` file following the schema in `design/storage/file-structure/schema-rules/agents.md`.

Section order:
1. `## What This Is`
2. `## Scope Boundary`
3. `## File Types`
4. `## Navigation Patterns`
5. `## Slug Conventions`
6. `## Adaptive Depth`

---

## Section-by-Section Rules

### What This Is

- 2–3 sentences maximum
- State: what the context hub is, what repos it tracks, and how it is kept current
- No architecture details, no implementation details
- Written for a cold-start agent that has never seen this system

Example form (not to be copied verbatim):
> "This is the context hub for {org name}. It holds structured, LLM-native context files for all tracked backend and frontend repos. Files are updated automatically on PR merge and kept within an 18-month lookback window."

---

### Scope Boundary

- One bullet per absent data type
- Include: source code, live PR state, real-time metrics, runtime logs, secrets and credentials
- Add any deployment-specific absent types from the inputs
- Format: `{absent data type} — {where to find it, if applicable}`
- Omit the "where to find it" clause if no tracked alternative exists

---

### File Types

- One row per file type in the storage layer
- `Read Intent`: copy exactly from the read intent defined in the schema rules for that file type — do not paraphrase
- `When to Fetch`: the triggering query that makes this file the right target; must be specific enough for an agent to decide without ambiguity
- Do not add file types that do not exist in the current storage structure

---

### Navigation Patterns

- One row per distinct query pattern
- Must include all required rows defined in the schema rules
- `Step 1` and `Step 2`: exact file paths or `{placeholder}` patterns — e.g. `INDEX.md`, `{repo}/overview.md`
- `Hops`: integer — number of GitHub API calls required to answer the query
- Do not add patterns for query types that do not map to existing file types

---

### Slug Conventions

- Derive repo slug format from the `context/` directory naming convention in this deployment
- Derive feature slug format from existing feature filenames, or from the slug convention spec in inputs
- Write as explicit rules, not descriptions — an agent must be able to construct a valid slug from these rules alone

---

### Adaptive Depth

- Populate from the adaptive depth config input
- Level 1: default state — inline feature table in `INDEX.md`
- Level 2: post-transition state — pointer line in `INDEX.md` pointing to `context/{repo}/features.md`
- State clearly what an agent should do differently when it encounters a Level 2 pointer vs a Level 1 table

---

## Quality Constraints

- **No repo-specific content.** No repo names, feature names, or actual slugs — only `{placeholder}` examples.
- **No fabrication.** Every file type, navigation pattern, and slug rule must come from inputs or schema rules. Do not invent patterns that do not exist.
- **Navigation Patterns table must be exhaustive.** An agent must be able to navigate the entire system using only this table. Missing patterns force guessing.
- **File Types Read Intent must match schema rules verbatim.** Do not paraphrase read intents — copy them exactly.
- **Scope Boundary is explicit, not implied.** Do not rely on absence to communicate limits.
- **No prose.** Tables and short bullet lists only. No narrative paragraphs.
