# CONTEXT.md — Schema Design Document

---

## Purpose

CONTEXT.md is the repo-level orientation file for an LLM. It answers one question: **what does an LLM need to know about this repo before it can work on any feature within it?**

It is not a feature reference. It is not an API catalogue. It is not documentation for humans. It is the minimum structured context that orients an LLM at session start and enables cross-repo integration without opening any other file.

---

## First Principles

These principles govern every decision about what belongs in CONTEXT.md. Before adding anything, it must pass all of them.

**1. LLM-first, not human-first.**
Every section exists because an LLM needs it to reason correctly. Not because a human might find it useful to read. If a section's value is "good to have" rather than "LLM produces wrong output without this" — it does not belong.

**2. Repo-wide or nothing.**
CONTEXT.md contains only facts that apply across the entire repo — to every feature, every integration, every session. Anything scoped to a specific feature belongs in that feature's file. If you find yourself writing feature-specific detail in CONTEXT.md, it is in the wrong place.

**3. No duplication.**
If the information already exists in INDEX.md, in a feature file, or in git history — it does not go in CONTEXT.md. Duplication creates two sources of truth. When one drifts, the LLM gets conflicting signals.

**4. Token budget is a hard constraint.**
CONTEXT.md for both the working repo and its dependencies are loaded at session start. Every token in CONTEXT.md is consumed before the LLM writes a single line of code. The file must stay under 400 tokens. If adding a section pushes past this, something else must be removed or moved to a feature file.

**5. Absence of a section is valid.**
If a repo has no external dependencies, Integration Contracts has one line: "None." If the infrastructure is simple, Infrastructure has three lines. Incomplete sections filled with placeholders are worse than honest empty sections — they teach the LLM wrong facts.

**6. Write pipeline compatibility.**
Every field the automated PR hook needs to read or update must be in front matter as structured data — not buried in prose. Prose is for LLM consumption. Front matter is for pipeline consumption. Never mix the two.

---

## How Sections Were Chosen

Each section was chosen by asking: **what question must CONTEXT.md answer that cannot be answered by any other file in the context hub?**

- What is this repo and what are its boundaries? → **Overview**
- How is this repo structured and what patterns must new code follow? → **Architecture**
- How does this repo connect to other repos at runtime? → **Integration Contracts**
- What operational facts apply across the entire repo? → **Infrastructure**
- What is the machine-readable identity and state of this file? → **Front matter**

Any question answerable by a feature file, INDEX.md, or git history was deliberately excluded.

---

## Schema

### Front Matter

```yaml
---
repo: [repo-name]
github_org: [org-name]
github_repo: [github-repo-name]
owner: @[github-username]
fallback_owner: @[github-username]
stack: [comma separated — language, framework, key libraries]
depends_on: [repo-name, repo-name]
depended_on_by: [repo-name]
last_synced_pr: [pr-number]
last_updated: [YYYY-MM-DD]
---
```

**Why each field exists:**

`repo`, `github_org`, `github_repo` — identity fields used by the write pipeline to route PR hook updates to the correct file. Used by the LLM to construct GitHub MCP calls when fetching source files.

`owner`, `fallback_owner` — HITL routing. When the PR hook detects an ambiguous PR or a token threshold is crossed, it resolves who to DM from these fields. Not used by the LLM for code generation.

`stack` — primes the LLM's reasoning before it reads any prose. Knowing the repo is TypeScript + Express + MongoDB means the LLM does not waste tokens inferring this from Architecture.

`depends_on`, `depended_on_by` — the dependency graph in structured form. The LLM reads these to know which other repos' CONTEXT.md files are relevant for a session. The write pipeline reads these to know which Integration Contracts sections to check when a dependency changes.

`last_synced_pr` — write pipeline deduplication. The PR hook checks this before processing to avoid double-updating a file. Not used by the LLM.

`last_updated` — LLM freshness signal. If the LLM sees a date that is months old, it can flag that context may be stale. Also used by the write pipeline to update on each commit.

---

### Overview

**Job:** Answer "what is this repo" in 3 sentences.

**Structure:**
```
Sentence 1: What this repo does and who its primary users or consumers are.
Sentence 2: What this repo explicitly does NOT do.
Sentence 3: Who owns it and what team or domain it belongs to.
```

**Why it exists:**
An LLM starting a session needs immediate orientation before reading anything else. Without this, it infers purpose from directory structure — which is slower, token-expensive, and sometimes wrong. The "does NOT do" sentence is as important as what it does — it prevents the LLM from attempting out-of-scope work and producing code that belongs in a different repo.

**Hard limit:** 3 sentences. Never more. If the overview needs more, the repo's purpose is not clearly defined — which is a product problem, not a documentation problem.

---

### Architecture

**Job:** Tell the LLM where to put new code and what patterns to follow before it opens a single file.

**Structure:**
```
Directory map — top-level directories with one-line purpose each.
Patterns — named patterns in use with the convention for applying them.
Conventions — rules that apply to all new code in this repo.
```

**Why it exists:**
A directory listing alone tells the LLM what exists. Architecture tells the LLM what the structure means and how to extend it. Without this, the LLM writes code that is functionally correct but structurally wrong — logic in the wrong layer, patterns not followed, new files placed in the wrong directory.

The patterns section is specifically for structural patterns — factory, registry, repository, event-driven — that are not obvious from the directory structure alone. If the repo uses a registry + implementation pattern, the LLM must know to register new implementations or the new code is incomplete regardless of functional correctness.

**What does NOT belong:**
Feature-specific file lists. Those are in feature files. This section describes the shape of the repo, not the contents of any specific feature.

---

### Integration Contracts

**Job:** Tell the LLM how this repo connects to other repos at runtime — without opening any feature file.

**Structure:**
```
Exposes — what this repo offers to other repos, described at the
          service level not the endpoint level.
Consumes — what external repos or services this repo calls.
Auth convention — repo-wide auth pattern applied to all endpoints.
Client pattern — how consuming repos should call this service.
```

**Why it exists:**
Cross-repo integration requires knowing two things before looking at any feature: the dependency exists, and the auth convention. These are repo-wide facts. If they lived in feature files, every feature file would duplicate the auth convention. If they lived nowhere, the LLM would invent auth patterns.

**What does NOT belong:**
Specific API endpoints, request shapes, response contracts. These are feature-scoped. They belong in feature files. A consuming LLM that needs to call the collections API reads the collections feature file — not the Integration Contracts section. Integration Contracts says "this repo exposes a REST API for collection management." The feature file says exactly how.

This section must never grow with new features. Adding a new feature to fc-dream-stream does not change Integration Contracts. Only adding a new dependency relationship or changing the repo-wide auth convention triggers an update here.

---

### Infrastructure

**Job:** Tell the LLM the operational facts that apply across the entire repo — database, runtime, environment, deployment.

**Structure:**
```
Database — type, ODM/driver, connection pattern.
Runtime — language version, framework version, key dependencies.
Environment — key env vars the LLM will need to reference in generated code.
Deployment — where this runs, CI/CD trigger, environment names.
```

**Why it exists:**
An LLM generating code that connects to a database, reads an env var, or references a deployment environment needs these facts upfront. Without them, it invents connection strings, hardcodes URLs, or uses wrong env var names. These are repo-wide facts — they apply to every feature equally — so they belong in CONTEXT.md rather than in every feature file.

CI/CD belongs here, not in Integration Contracts. CI/CD is an operational fact about how the repo runs, not about how repos communicate with each other. Deployment target and pipeline details are the same category as database connection — infrastructure, not integration.

**What does NOT belong:**
Feature-specific config or environment variables scoped to one feature. If an env var is only read by one service or one integration, it belongs in that feature file. Only env vars that appear across multiple features or that an LLM would need regardless of which feature it is working on belong here.

---

## Complete Schema Reference

```markdown
---
repo:
github_org:
github_repo:
owner:
fallback_owner:
stack:
depends_on: []
depended_on_by: []
last_synced_pr:
last_updated:
---

## Overview
[3 sentences. What it does. What it does not do. Who owns it.]

## Architecture

**Structure:**
[top-level directories with one-line purpose each]

**Patterns:**
[named patterns in use and the convention for applying them]

**Conventions:**
[rules that apply to all new code]

## Integration Contracts

### Exposes
[service-level description of what this repo offers]

### Consumes
[external repos or services this repo calls]

### Auth convention
[repo-wide auth pattern — headers, tokens, middleware]

### Client pattern
[how consuming repos connect to this service]

## Infrastructure

**Database:** [type, ODM, connection pattern]
**Runtime:** [language version, framework, key deps]
**Environment:** [key env vars and what they configure]
**Deployment:** [where it runs, CI/CD trigger, environment names]
```

---

## Token Budget Check

A correctly written CONTEXT.md should stay under 400 tokens. Here is the expected contribution per section:

| Section | Expected Tokens |
|---------|----------------|
| Front matter | 60–80 |
| Overview | 40–60 |
| Architecture | 80–120 |
| Integration Contracts | 60–100 |
| Infrastructure | 40–80 |
| **Total** | **280–440** |

If any section exceeds its budget, the content is either too detailed for repo-level or belongs in a feature file. Trim to the section's single job and move the rest.
