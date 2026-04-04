# Database Choice: Git Repo (File-Based) over SQL and NoSQL

## Why not SQL

SQL earns its value when data has a fixed schema, typed fields, and relationships that benefit from joins and aggregations. The context layer's 88 data types are predominantly free-form prose — design decisions, architecture overviews, runbooks, known issues. Storing these in SQL means TEXT columns. There is no query advantage over a file for text blobs. Schema rigidity is a cost with no corresponding benefit for this data shape.

## Why not NoSQL (MongoDB)

MongoDB is the closest alternative. A document per repo, subdocuments per category, schema flexibility, no joins. The argument for MongoDB is real on three dimensions:

**Where MongoDB wins:**
- **Precise field projection.** MongoDB fetches exactly the fields requested. File-based fetches the whole file.
- **Cross-repo aggregation.** One aggregation pipeline query across all repo documents. File-based requires N file reads for cross-repo queries.
- **Atomic field-level writes.** `$set` on one field is truly atomic. File-based uses a read-modify-write cycle.

**Why these advantages are insufficient for this use case:**

1. **Precision is not the right optimisation for LLM consumers.** MongoDB's field projection optimises for programmatic consumers. An LLM benefits from full thematic context — the nuance, notes, and caveats around a data point, not just the data point itself. Full file reads are not wasteful here; they are richer.

2. **Cross-repo aggregation is the minority access pattern.** The dominant pattern is `(repo, category) → content`. Cross-repo queries exist but are less frequent. This gap is closed by pre-computing an org-level index file at write time (principle 7 and 9), not by adopting a database server.

3. **Write granularity is document-level, not field-level.** The context layer never updates a single field in isolation. It rewrites a thematic section — ownership context, dependency map, decision log entry. MongoDB's atomic `$set` is solving a problem this system does not have.

4. **The values are text blobs.** MongoDB's aggregation pipeline power is over structured fields — enums, numbers, booleans, arrays of IDs. Roughly 20 of the 88 data types are structured enough to benefit from this. The remaining ~68 are prose. For those, MongoDB fetches a text blob, the same as a file fetch. The query engine adds complexity without adding capability.

5. **Result format requires transformation.** MongoDB returns JSON/BSON. The MCP tool must transform this into readable prose before presenting it to the LLM. File-based returns markdown directly — no transformation layer needed.

## Why Git repo (file-based)

**1. Native versioning.**
Auditability, rollback, and temporal queries come for free. Every write is a commit. Who changed what, when, and why is queryable without any additional design. MongoDB requires explicit event sourcing or audit log design to achieve the same.

**2. No added infrastructure.**
Git on GitHub is zero-ops, assuming the org already uses GitHub. No server to provision, scale, back up, or monitor. MongoDB is an additional system to operate indefinitely.

**3. Data stays in the org's own GitHub.**
No third-party database service handles proprietary codebase context. This satisfies IP and compliance requirements without any additional configuration.

**4. Data is predominantly prose.**
The majority of the 88 data types are free-form text. For prose data, file-based and MongoDB are equivalent on fetch cost. File-based has no transformation step; MongoDB does. File-based wins on simplicity for the dominant data shape.

**5. Write unit is document-level.**
Writes rewrite a thematic file, not individual fields. This aligns exactly with how Git handles writes — a commit replaces file content. There is no mismatch between the write model and the storage model.

**6. HITL compatibility.**
The seeding process includes human-in-the-loop corrections via Slack. Repo owners and engineers edit markdown files directly. No database client, no query interface, no schema knowledge required. Git diff shows exactly what changed.

**7. File paths as self-describing schema.**
The directory structure and file names communicate the schema. `payments-service/ownership.md` tells the LLM what it will find before fetching. No schema discovery call needed. This is not possible with a database — the LLM must always query the schema first.

## Summary

| Criterion | File-based (Git) | SQL | NoSQL (MongoDB) |
|---|---|---|---|
| Data shape fit (prose-heavy) | Native | Poor | Acceptable |
| LLM consumption (no transformation) | Direct | Requires formatting | Requires formatting |
| Built-in versioning | Free | Must design explicitly | Must design explicitly |
| Write granularity fit | Document-level match | Overkill | Slight overkill |
| Cross-cutting queries | Pre-computed index | Excellent | Excellent |
| Infrastructure | Zero (uses existing GitHub) | Added | Added |
| HITL editing | Native | Requires tooling | Requires tooling |
| Schema self-description | File paths | Separate discovery needed | Separate discovery needed |
| IP / data sovereignty | Org's own GitHub | Depends on hosting | Depends on hosting |

File-based wins because the data shape, write granularity, and LLM access model all align with it. MongoDB's advantages — aggregation and atomic writes — address patterns that are either in the minority or solvable through write-time pre-computation without adopting a database server.
