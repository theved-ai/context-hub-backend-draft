# Schema Rules — decisions.md

One file per repo. Append-only write.
Read intent: Why was this built the way it was? What alternatives were rejected? What incidents have occurred?
No front matter — repo identity is in `overview.md`. File is keyed to its repo via directory path.

---

## Structure

Two root sections. Each contains a repeating entry pattern.

```
## Architecture Decision Records
### {Title} — {YYYY-MM-DD}
(one block per ADR, newest first)

## Incident History
### {Title} — {YYYY-MM-DD}
(one block per incident, newest first)
```

`Incident History` is a self-contained block so it can move to `incidents.md` intact if Rule 6 fires.

---

## Architecture Decision Records

One H3 block per ADR. Newest entry first.

### Entry format

```markdown
### {Decision Title} — {YYYY-MM-DD}

**Status:** {proposed | accepted | deprecated | superseded}

**Context:** {What problem prompted this decision. What constraints or forces were at play.}

**Decision:** {What was decided. Specific and unambiguous.}

**Alternatives Rejected:**
- {Alternative} — {Why it was rejected}

**Consequences:**
- {What changes as a result of this decision}

---
```

### Field rules

**Status:**
- `proposed` — under discussion, not yet implemented
- `accepted` — implemented and currently in effect
- `deprecated` — was accepted, no longer applies (superseded or removed)
- `superseded` — replaced by a newer ADR; include a forward reference: `Superseded by: ### {Title} — {Date}`

**Context:**
- 2–5 sentences maximum
- Names the specific problem, not general background
- Include constraints that narrowed the option space (performance target, org policy, existing infra)

**Decision:**
- One paragraph maximum
- Specific: names the chosen technology, pattern, or rule — not "we decided to improve X"

**Alternatives Rejected:**
- One bullet per alternative
- Format: `{what was considered} — {why it was rejected}`
- Must name at least one alternative if the decision was non-trivial
- Omit if the decision had no meaningful alternatives (e.g. mandated by org policy)

**Consequences:**
- One bullet per consequence
- Covers both positive effects and trade-offs accepted
- Written in present tense: what is now true as a result

---

## Incident History

One H3 block per incident. Newest entry first.

### Entry format

```markdown
### {Incident Title} — {YYYY-MM-DD}

**Severity:** {P0 | P1 | P2 | P3}

**Root Cause:** {One sentence. Specific mechanism, not symptom.}

**Failure Class:** {Category label — e.g. DB connection exhaustion, upstream timeout cascade, config drift, memory leak, bad deploy}

**Action Items:**

| Item | Owner | Status |
|------|-------|--------|
| | | done \| in-progress \| abandoned |

**Monitoring Gaps:**
- {Gap identified from this incident — what was missing that delayed detection or diagnosis}

---
```

### Field rules

**Severity:**
- `P0` — full service outage
- `P1` — partial outage or severe degradation affecting users
- `P2` — degraded experience, no data loss
- `P3` — internal tool or non-critical path affected

**Root Cause:**
- One sentence. Names the mechanism that caused the incident — not the symptom.
- Bad form: "The service went down due to high load"
- Good form: "Connection pool exhausted because a slow query held connections for >30s under peak traffic"

**Failure Class:**
- Free-form label. Consistent labelling across entries enables pattern recognition across incidents.
- Reuse labels when the same class recurs — exact match required for pattern detection.

**Action Items:**
- One row per item
- `Owner`: team slug or role — not a person name
- `Status`: `done` (implemented), `in-progress` (work underway), `abandoned` (explicitly decided not to do)
- Omit the table if no action items were generated

**Monitoring Gaps:**
- One bullet per gap
- Describes what observability was absent that delayed detection, diagnosis, or resolution
- Omit if no gaps were identified

---

## Write Behavior

**Append-only:** New entries are prepended (newest first). Existing entries are never modified.

**Pruning:** Entries older than 18 months from the current write date are dropped at write time. Pruning is applied independently to each section — an old ADR is not pruned just because an incident entry at the same date is.

**ADR write trigger:** PR merge — extract if a design decision is detected in the diff or PR description.

**Incident write trigger:** Post-incident review completed. Entry is written when the RCA is finalized, not when the incident occurs.

---

## Write Triggers

| Signal | Section Updated |
|--------|----------------|
| PR merge (design decision detected) | Architecture Decision Records |
| Incident RCA finalized | Incident History |
| Action item status changes | Incident History — update existing entry |
