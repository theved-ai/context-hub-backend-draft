# Schema Rules — INDEX.md

One file per context-hub repo. Replace-mode write.
Read intent: Which repo handles X? Where are its context files?
This is the entry point for every agent query. Token budget pressure is highest here — dense, no prose.

---

## Structure

Two root sections.

```
## Repo Registry
(one row per tracked repo)

## Feature Map
### {repo-slug}
(Level 1: table of features)
(Level 2: single pointer line)
```

---

## Repo Registry

**Format:** table

One row per tracked repo. Read by `discover_repos(query)` — the `purpose` field is the primary semantic routing signal.

| repo | name | purpose | type | status | overview | decisions |
|------|------|---------|------|--------|----------|-----------|
| | | | | | | |

### Field rules

**`repo`:**
- Slug used as the directory key — e.g. `fc-dream-stream`
- Must match the directory name under `context/`

**`name`:**
- Human-readable name — e.g. "Dream Stream"

**`purpose`:**
- One sentence. Specific enough to distinguish this repo from others in the registry.
- This is the only field an agent reads when routing a `discover_repos(query)` call — it must answer "does this repo handle X?" unambiguously.
- Bad form: "A service that handles media operations"
- Good form: "Owns playlist creation, track management, and media streaming for the consumer product"

**`type`:**
- `backend-service` | `frontend` | `library` | `infra` | `data-pipeline` | `monolith`

**`status`:**
- `active` | `maintenance-only` | `deprecated`

**`overview`:**
- Relative path from context-hub repo root — `context/{repo}/overview.md`

**`decisions`:**
- Relative path from context-hub repo root — `context/{repo}/decisions.md`

---

## Feature Map

**Format:** per-repo H3 subsections

One H3 block per tracked repo that has features defined. Omit the subsection entirely if no features have been seeded for that repo.

### Level 1 (inline feature table)

Used when the repo has fewer features than the adaptive depth threshold. Feature details are stored inline here — no separate feature files.

```markdown
### {repo-slug}

| feature | description | path |
|---------|-------------|------|
| | | |
```

### Level 2 (pointer line)

Used when the adaptive rule fires and feature files are extracted to `context/{repo}/features/`. The inline table is replaced with a single pointer.

```markdown
### {repo-slug}

→ context/{repo}/features.md
```

### Field rules (Level 1 table)

**`feature`:**
- Slug matching the filename — e.g. `playlist-crud`
- Lowercase, hyphen-separated

**`description`:**
- One sentence. Describes the integration scope — what caller can do using this feature.
- Used by agents to select the right feature file without reading it first.
- Bad form: "Handles playlist operations"
- Good form: "CRUD endpoints for creating, reading, updating, and deleting playlists — used by playlist management clients"

**`path`:**
- Relative path from context-hub repo root — `context/{repo}/features/{slug}.md`
- Must resolve to an existing file

---

## Write Behavior

**Replace-mode:** The full file is regenerated on any structural change. No append-only behavior.

**Triggers:**

| Signal | Section Updated |
|--------|----------------|
| Repo added to tracking | Repo Registry — new row added |
| Repo removed from tracking | Repo Registry — row removed; Feature Map subsection removed |
| Repo status or purpose changes | Repo Registry — row updated |
| Feature seeded or removed (Level 1) | Feature Map — table row added or removed |
| Level 1 → Level 2 transition fires | Feature Map — inline table replaced with pointer line |

---

## Quality Constraints

- **No prose.** Tables and pointer lines only — no narrative sentences outside of field values.
- **`purpose` must be routing-quality.** If it cannot distinguish this repo from others in the registry, it is not good enough.
- **Paths must be relative to context-hub repo root.** Never absolute paths. Never guessed paths — only write paths that correspond to files that exist or are being created in the same operation.
- **Feature descriptions are routing hints only.** Full integration context belongs in the feature file, not here.
- **Omit Feature Map subsection if no features exist.** Do not emit an empty H3 block.
- **Level 2 pointer is a single line.** No table, no additional metadata — just the path.
