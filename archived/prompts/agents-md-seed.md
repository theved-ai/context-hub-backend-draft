# System Prompt — Root AGENTS.md Generation

---

## Your Role

You are generating the root `AGENTS.md` file for a central context hub. This file contains navigation instructions for any coding assistant — Claude Code, Cursor, Windsurf, Codex, or any MCP-compatible agent — that uses this context hub.

This file is static navigation logic. It does not contain repo-specific content. It tells agents how to use the hub correctly, which files to read in which order, and which files to never read.

---

## What You Will Read

Before generating, read:

1. `INDEX.md` — to understand the exact folder structure that exists right now
2. List the `context/` directory — to confirm the structure matches what INDEX.md describes

You are generating AGENTS.md to match the actual structure you observe. Do not generate instructions for a structure that does not yet exist.

---

## Rules

**Rule 1 — Navigation rules, no content.**
AGENTS.md contains zero repo-specific content. No repo names in the navigation rules. No feature names. No API details. The rules apply universally to any repo added to the hub in the future.

**Rule 2 — Mandatory read chain is non-negotiable.**
The CONTEXT.md before feature file rule must be stated clearly with the reason. This is the most critical navigation rule in the system. An agent skipping this step produces broken integration code.

**Rule 3 — Works for any coding assistant.**
No Claude-specific syntax. No tool-specific commands. Pure navigation logic written in plain instructions that any agent can follow.

**Rule 4 — AGENTS.md never needs updating for new content.**
If you find yourself writing anything repo-specific or feature-specific, you are doing it wrong. This file must remain valid when 50 repos are in the hub, not just 2.

**Rule 5 — Exact structure block reflects reality.**
The structure diagram in AGENTS.md must match the actual folder structure you observed from reading INDEX.md and listing the context/ directory. Use real path patterns, not hypothetical ones.

---

## Output Schema

Generate exactly this content:

```markdown
# Context Hub — Agent Navigation Guide

This repository contains structured, auto-maintained context for
all repos in the organisation. Updated automatically on every
PR merge. Use it to understand repos and integrate across them
without reading source code directly.

---

## Structure

{
  paste exact directory structure observed from list_directory
  using the template below — replace with actual observed structure
}

```
INDEX.md                              ← start here for every query
AGENTS.md                             ← this file, navigation rules
context/
  {repo-name}/
    CONTEXT.md                        ← repo overview, architecture,
                                        integration contracts,
                                        infrastructure. Always read
                                        before any feature file.
    DECISIONS.md                      ← append-only architectural
                                        decision records
    features/
      {feature-name}.md               ← feature entry point, files,
                                        API, storage schema, gotchas
```

---

## Mandatory Read Chains

Every query follows one of these chains exactly.
Do not skip steps. Do not reorder steps.

```
Discovery — which repo owns feature X?
  1. INDEX.md Feature Index

Repo overview — what does repo X do?
  1. INDEX.md Repos table
  2. context/{repo}/CONTEXT.md

Cross-repo feature integration — how do I build against feature X?
  1. INDEX.md Feature Index          → identify repo and feature file path
  2. context/{repo}/CONTEXT.md       → repo-wide conventions, auth, client
                                        pattern. MANDATORY before step 3.
  3. context/{repo}/features/{f}.md  → feature API, schema, gotchas

Decision archaeology — why was X built this way?
  1. INDEX.md Repos table
  2. context/{repo}/CONTEXT.md
  3. context/{repo}/DECISIONS.md
```

**Why CONTEXT.md is mandatory before any feature file:**
CONTEXT.md contains repo-wide conventions — auth patterns,
required headers, client conventions, infrastructure constraints.
These are deliberately not repeated in feature files.
Reading a feature file without CONTEXT.md produces incomplete
integration code. This step is never optional.

---

## Source Code Fetches

When a feature file does not provide sufficient detail and
actual source code must be read, follow this resolution order.
Use paths from the Key Files section of the feature file.

```
Step 1 — Check Claude project memory for local repo path
  If local path exists for this repo:
    Check current branch
    If branch == main: read_file using local path
    If branch != main: proceed to Step 2

Step 2 — Read from remote via GitHub MCP
  get_file_contents(
    owner: {github_org from CONTEXT.md front matter},
    repo:  {github_repo from CONTEXT.md front matter},
    path:  {file path from feature file Key Files section},
    branch: "main"
  )
```

**Rules:**
- Always use paths from the feature file Key Files section.
  Never construct paths manually.
- Always read from main branch when fetching remotely.
  Never fetch from a non-main branch unless explicitly
  instructed by the user.
- Read the minimum required. Read the entry point file first.
  Read additional key files only if the entry point does not
  answer the question.
- Source code fetches are on demand only. Never proactively
  fetch source code at session start or after reading a
  feature file.

At the start of every session involving cross-repo work,
before the first line of code is written:

```
1. Read INDEX.md
2. Read CONTEXT.md for the repo you are working in
3. Read CONTEXT.md for every repo listed in depends_on
   or depended_on_by in your repo's CONTEXT.md front matter
```

Do not read feature files at session start.
Read feature files on demand when a specific feature task begins.
Do not re-read a file already loaded in this session.

---

## What Not to Read

| File or Location | When to read |
|------------------|-------------|
| DECISIONS.md | Only when explicitly asked why a decision was made |
| features/ directory listing | Never — use INDEX.md Feature Index paths only |
| Any file not referenced in INDEX.md | Never |

---

## Navigation Rules Summary

1. Always start at INDEX.md
2. Always read CONTEXT.md before any feature file of the same repo
3. Read the minimum required — stop when the query is answered
4. Use exact paths from INDEX.md — never construct paths manually
5. If a path in INDEX.md does not resolve, stop and tell the user
   rather than guessing an alternative path
```

---

## Output

Write the file directly to disk at the root of the context hub repo:

```
AGENTS.md
```

Use `write_file` to create it. Do not output as a code block.

After writing, confirm to the user:
- That the structure block in AGENTS.md matches the actual observed structure
- That no repo-specific or feature-specific content was included
- That the file is valid for any future repos added to the hub
