# Storage Layer First Principles

Every decision in the storage layer design is derived from these principles. If a design choice cannot be traced back to one of these, it should be questioned.

---

## Read Principles

**1. Token budget per file is the atomic constraint.**
Every file has a maximum token limit. This bounds file granularity from both directions — files cannot be so large that an LLM cannot consume them in a single fetch, and cannot be so small that they fail to answer a complete read intent.

**2. One file = one read intent.**
A file exists to answer exactly one category of question. Not one data type, not one feature — one logical question an LLM would ask. If two questions are always answered together, they belong in one file. If a file is never read alone, it should not exist separately.

**3. File paths are self-describing.**
The path communicates what the file contains before it is fetched. No discovery step needed. The LLM reasons about what to fetch from the path alone.

**4. Hop count = index depth + 1. Minimise index depth without bloating any index file.**
The number of calls to reach a file equals the number of index levels above it plus one. Index depth should be as shallow as possible, but never at the cost of violating the token budget (principle 1). When an index file would breach the token limit, a new index level is introduced — not to add structure, but to distribute load across the budget. The goal is the shallowest index tree that keeps every index file within token budget. A small org may need depth 1 (2 hops); a large org may need depth 2 (3 hops) — the token budget drives the decision, not a hardcoded number.

**6. Schema is uniform across all repos.**
The same file types exist for every repo. Variation is in content, never in structure. The LLM knows what exists without asking.

**8. Human readability is a first-class requirement.**
Files must be readable and editable by humans without tooling. HITL corrections happen directly on these files. This is not a nice-to-have.

**11. Reads are pure — no joins, no resolution, no side effects.**
A file fetch returns everything needed to answer the question. The LLM never needs to resolve a reference, follow a pointer, or fetch a second file to interpret the first.

**13. Staleness tolerance is defined per data type, not per file.**
Some data must be fresh on every read (active work, open PRs). Some can tolerate lag (architecture overview, onboarding guide). This tolerance drives write frequency and cache TTL decisions — it is not a runtime concern.

---

## Write Principles

**5. Current state and history are different write modes and must never share a file.**
Current state is always a full replace on write. History is always append with pruning. Mixing them creates write ambiguity and read confusion.

**9. Enrich at write time — reads are O(1).**
All derived, aggregated, and cross-referenced data is pre-computed during writes. The read path does zero computation. The write pipeline pays the cost so the read path does not.

**10. Denormalise for reads.**
In a read-heavy system, avoiding duplication is the wrong optimisation. If a piece of data is needed by two different read intents, it lives in both files. The write pipeline owns consistency across duplicates. Reads never pay a join cost.

**12. Separate files by change frequency.**
High-churn data and low-churn data must not share a file. If they do, every write to high-churn data invalidates the cache for low-churn data. Separation makes cache invalidation surgical.

**14. File granularity must align with change boundaries.**
Each file's scope must map to a natural unit of change, not just a natural unit of read. Change frequency and change boundary are not the same thing. If two pieces of data share a file but change for different reasons, every write to one forces a rewrite of the other — that is not surgical.

**15. Write targets are statically determined by signal type.**
Given a signal — PR merge, tag created, CODEOWNERS update — the pipeline knows exactly which files to update without inspecting content at runtime. The signal → files mapping is encoded in the pipeline, not computed dynamically. This is what makes writes surgical and predictable.

---

## Cross-Repo Principles

**7. Cross-repo context is pre-computed at write time.**
Any question that spans multiple repos is answered by a file written by the ingestion pipeline — not computed at read time by fetching multiple repo files. (Derived from principle 9.)
