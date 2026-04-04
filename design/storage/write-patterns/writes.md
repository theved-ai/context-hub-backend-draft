# Write Patterns

Writes to the context layer happen via two processes: **Seeding** (one-time bootstrap per repo) and **Incremental Ingestion** (ongoing freshness driven by signals).

Scope: repo-specific context only.

---

## 1. Seeding

Triggered once per repo when onboarding to the context layer.

### Inputs

| Input | Source | Notes |
|---|---|---|
| Source code + commit history | Git repo | Default lookback window: ~18 months. Full history risks surfacing pre-pivot/pre-rewrite context that is actively misleading. |
| Technical documents | Confluence, Google Docs, GitHub wiki | Filter by last-modified date — stale docs (e.g. >18 months with no updates) should be flagged as low-confidence or skipped. |
| HITL with repo owner | Slack (or configured channel) | Structured questionnaire, not freeform chat. Fills gaps that source code and docs don't cover. |

### What seeding writes

- Full repo identity and metadata
- Architecture overview and module map (distilled from source + commit history)
- Design decisions and rationale (distilled from commit messages, PR descriptions, ADRs, docs)
- Module/file-level ownership (from CODEOWNERS + git log authorship)
- Dependency map (internal and external)
- API contracts and integration points
- Build, test, and deployment process
- Known issues and tech debt
- Observability setup (dashboards, alerts, runbook locations)
- On-call and escalation path
- Service maturity / stability tier
- Repo lifecycle status
- SLA / SLO targets
- Environment topology
- Security and compliance posture
- Active RFCs / open design proposals
- Test coverage and known flaky tests
- All other data types in master that are derivable from seeding inputs

---

## 2. Incremental Ingestion Signals

### Signals

| Signal | Trigger | What changes |
|---|---|---|
| PR merge | GitHub webhook: `pull_request: closed + merged` | Code changes, dependency changes, design decisions surfaced in PR description and review, module ownership if CODEOWNERS touched |
| Direct commit push | GitHub webhook: `push` to default branch | Same as PR merge but for teams that commit directly |
| Tag created | GitHub webhook: `create` (type: tag) | Version history, changelog, migration notes, released API contract snapshot |
| CODEOWNERS / repo settings update | GitHub webhook: `push` (file path filter: `CODEOWNERS`, `.github/`) | Module ownership, reviewer assignments, repo-level configuration |

### Per-signal write scope

**PR merge / Direct commit push**
- Update: changed modules and their owners
- Update: dependency versions if lockfile or manifest changed
- Update: API contracts if spec files changed (OpenAPI, proto, etc.)
- Update: design decisions — extract from PR title, description, and linked issue
- Update: known issues / tech debt if issue references are present in commit/PR
- Update: test coverage delta if CI results are attached
- Update: active RFCs / open proposals if any are closed or modified by this change
- Update: build or deployment process if CI/CD config files changed

**Tag created**
- Append: version history entry with tag name, date, and changelog (from tag message or CHANGELOG.md)
- Snapshot: API contract at this version (if spec file present)
- Update: repo lifecycle status if tag message or changelog signals deprecation or GA

**CODEOWNERS / repo settings update**
- Update: module/file-level ownership map
- Update: designated reviewers per module

---

## 3. Write Principles

- **Distill, don't dump.** Commit history and docs are too large to store raw. The ingestion process summarises per module/area; storage holds the distilled output.
- **Confidence tagging.** Context derived from HITL or from stale docs should be tagged with a confidence level and source date so readers can weigh it appropriately.
- **Append for history, replace for current state.** Version history, incident history, and decision log are append-only. Everything else (ownership, API contract, dependency map) is replace-on-update.
- **Seeding sets the baseline; signals keep it current.** No re-seeding needed for ongoing freshness — signals handle all net-new changes after the seed point.
