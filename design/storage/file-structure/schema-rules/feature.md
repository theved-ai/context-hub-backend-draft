# Schema Rules — features/{feature-slug}.md

One file per feature per repo. Replace-mode write.
Read intent: Everything about one feature — enough to integrate against it, implement it, or modify it without reading source code.
No front matter — file is keyed to its repo and feature via directory path.

Sections ordered by read frequency (primacy principle). Most-accessed sections first.

---

## Structure

```
## API Contract
## Data Model
## Auth & Permissions
## Events
## External Dependencies
## Background Jobs
## Reliability
## Testing
## Gotchas
```

---

## API Contract

**Format:** entry point line + request/response tables

The primary integration surface. Read by every caller.

**Entry point:**

```
{method} {path}   — or —   {queue/topic name} (consumer)   — or —   cron: {schedule expression}
```

One line. The exact route, queue name, or cron expression. No prose.

**Request:**

| Field | Type | Required | Constraints | Notes |
|-------|------|----------|-------------|-------|
| | | yes \| no | | |

**Response:**

| Field | Type | Always Present | Notes |
|-------|------|---------------|-------|
| | | yes \| no | |

**Auth:** {scheme} — {what is required, e.g. "Bearer JWT, must have scope:playlist.write"}

**Rate limits:**

| Limit | Scope | Behaviour on Breach |
|-------|-------|---------------------|
| | per-user \| per-tenant \| global | {HTTP 429 + retry-after header \| queue backpressure \| etc.} |

Omit Rate limits table if no rate limits apply.

---

## Data Model

**Format:** fields table per entity touched by this feature

One table per entity. Name the entity as a bold label above the table.

**{EntityName}:**

| Field | Type | Nullable | Constraints | Index |
|-------|------|----------|-------------|-------|
| | | yes \| no | | — \| btree \| hash \| etc. |

`Constraints`: include FK references, check constraints, uniqueness, default values.
`Index`: only indexes relevant to this feature's query patterns — not the full index list.

**Soft/hard delete convention:**
- {How deletion works for entities owned by this feature — e.g. "Soft delete via `deleted_at` timestamp. Queries must filter `WHERE deleted_at IS NULL` unless explicitly fetching archived records."}

**Transaction patterns:**
- {Rules for how writes are structured — e.g. "Playlist creation and initial track insertion are atomic — both succeed or neither does. Handled in a single DB transaction by the service layer."}
- {Consistency guarantees — e.g. "Read-after-write consistency within the same request context. No cross-region consistency guarantee."}

Omit Soft/hard delete and Transaction patterns if this feature performs no writes.

---

## Auth & Permissions

**Format:** roles table + enforcement rules

| Role | Can Do | Cannot Do |
|------|--------|-----------|
| | | |

Enforcement:
- {How checks are applied — e.g. "Role is extracted from JWT claims. Checked in middleware before handler executes."}
- {Trust boundaries — e.g. "Service-to-service calls use a shared internal API key. No per-user auth check on internal routes."}

---

## Events

**Format:** two sub-sections — emitted and consumed

### Emitted

| Event | Payload Schema | Delivery Guarantee | When Emitted |
|-------|---------------|-------------------|--------------|
| | | at-least-once \| exactly-once \| best-effort | |

`Payload Schema`: inline field list or reference to the request/response table above if identical.
`When Emitted`: the specific condition that triggers publication.

Omit this sub-section if this feature emits no events.

### Consumed

| Source Repo | Event | Expected Payload | Failure Behaviour |
|-------------|-------|-----------------|-------------------|
| | | | retry \| dead-letter \| discard |

`Failure Behaviour`: what happens if the event cannot be processed — retry policy, dead-letter queue, or silent discard.

Omit this sub-section if this feature consumes no events.

---

## External Dependencies

**Format:** table per dependency

APIs this feature calls out to, including calls to other tracked repos.

| Dependency | Repo / Service | Endpoint or Function | Timeout | Retry Policy | Failure Impact |
|-----------|---------------|---------------------|---------|--------------|---------------|
| | | | | | degraded \| hard failure \| skipped |

`Retry Policy`: max attempts, backoff strategy — e.g. "3 attempts, exponential backoff, max 2s".
`Failure Impact`: what happens to this feature's response if this dependency fails.

Omit this section if this feature makes no external calls.

---

## Background Jobs

**Format:** table

| Job Name | Trigger | What It Touches | Idempotent | Drain Required Before Deploy |
|----------|---------|----------------|------------|------------------------------|
| | cron: {expr} \| event: {name} \| manual | | yes \| no | yes \| no |

`Drain Required Before Deploy`: whether in-flight jobs must complete before a deploy is safe.

Omit this section if this feature owns no background jobs.

---

## Reliability

**Format:** sub-sections for caching, error formats, and performance

### Caching

| What Is Cached | Cache Layer | TTL | Invalidation Trigger |
|---------------|------------|-----|---------------------|
| | | | |

Omit this sub-section if this feature performs no caching.

### Error Formats

Feature-specific error codes and response shapes. Repo-level error conventions are in `operations.md` — only list here what is specific to this feature.

| Code | Meaning | HTTP Status | When Returned |
|------|---------|-------------|---------------|
| | | | |

`Code`: feature-specific error code (e.g. `PLAYLIST_NOT_FOUND`).

### Performance

| Characteristic | Detail |
|---------------|--------|
| Hot paths | {Endpoints or operations that are called at high frequency} |
| N+1 risks | {Query patterns that expand under load — note the condition} |
| Known throughput ceiling | {If a hard limit is known — e.g. "Bulk import capped at 500 items per request"} |

Omit rows where no information is available. Omit this sub-section entirely if no performance characteristics are known.

---

## Testing

**Format:** conventions list + flaky tests table

Conventions:
- {Rule: test type split for this feature — e.g. "Unit tests cover service layer only. Integration tests use a real DB — no mocks."}
- {Rule: test data setup — e.g. "Use `testutil.SeedPlaylist()` helper — do not insert directly into DB"}
- {Rule: CI vs local behaviour — e.g. "Integration tests are skipped in CI if INTEGRATION_TESTS=false is unset"}

Known flaky tests:

| Test | Flake Pattern | Workaround |
|------|--------------|------------|
| | | |

Omit Known flaky tests table if none exist.
Omit this section entirely if no testing conventions or flaky tests are known for this feature.

---

## Gotchas

**Format:** bullet list

Non-obvious behaviours, edge cases, and known traps. Read by anyone modifying or integrating this feature.

- {Gotcha — e.g. "Deleting a playlist does not cascade-delete its tracks. Orphaned tracks must be cleaned by the nightly `orphan_track_cleanup` job."}
- {Gotcha — e.g. "`updated_at` is not bumped when track order changes — only when playlist metadata changes."}

Omit this section if no gotchas are known.

---

## Source Files

**Format:** table

Files in the target repo that implement this feature. Written at seeding time; updated when PR moves implementation to new files.

| File | Role |
|------|------|
| | handler \| service \| store \| model \| job \| event-consumer |

---

## Write Behavior

**Replace-mode:** The full file is regenerated on each write.

**Write triggers:**

| Signal | Condition |
|--------|-----------|
| PR merge | Files, API contracts, data model, auth rules, events, or gotchas for this feature changed |

**Scope detection:** The ingestion pipeline determines which feature file to update based on which source files changed in the PR diff, matched against the Source Files table in each feature file.

---

## Quality Constraints

- **No repo-level data.** SLOs, circuit breakers, observability conventions, and deployment procedures belong in `operations.md` or `overview.md`. Do not duplicate them here.
- **Error formats are feature-specific only.** Repo-wide error format conventions are in `operations.md`. Only list codes that are unique to this feature.
- **Source files table is exhaustive.** If a file implements this feature, it must appear here — this is how the ingestion pipeline knows which feature to update on a PR merge.
- **Reads are pure (P11).** Every field a caller needs to integrate with this feature must be present in this file. Never force a second read of `overview.md` to complete the integration picture.
- **Denormalise for reads (P10).** If auth rules or error formats overlap with another feature, repeat them here. Consistency is the write pipeline's job.
- **Omit rather than placeholder.** If a section has no content, omit it. Do not write empty tables or "N/A" rows.
