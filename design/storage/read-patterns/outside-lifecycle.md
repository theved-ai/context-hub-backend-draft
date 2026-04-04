# Read Patterns — Outside Feature Lifecycle

All read use cases that arise outside the direct feature development lifecycle. Each category has two scopes: **single repo** (reads scoped to one repo) and **multi-repo** (reads that span across repo boundaries).

---

## 1. Developer Onboarding

A new developer or agent getting up to speed on a codebase.

### Single Repo
- What does this repo do at a high level — and what does it explicitly NOT do?
- How is it structured? What are the main components?
- What patterns and conventions does it use?
- What are the most important features to understand first?
- What are the non-obvious gotchas?
- How does data flow through the system?
- What external services does it depend on?
- How do I run this locally?
- Who owns which parts of the codebase — who do I ask for help on a specific module?

### Multi-Repo
- What repos exist in the org and what does each one do?
- Who owns each repo?
- How do the repos connect to each other?
- What is the overall system architecture end-to-end?
- What is the typical flow of a feature across repos?

---

## 2. API Consumer Onboarding

An external developer or team integrating against this repo's APIs without working on the repo itself.

### Single Repo
- What APIs does this repo expose?
- What is the auth model for calling these APIs?
- What are the request/response schemas for each endpoint?
- What error formats does it return?
- What are the rate limits or quotas?
- Are there deprecated endpoints I should avoid?
- What events does this repo emit that I can subscribe to?
- What are the known gotchas when integrating with this repo?

### Multi-Repo
- I need to call both repo Y and repo Z — what is the correct sequence?
- Do I authenticate once or separately per repo?
- What is the end-to-end flow when orchestrating across repo Y and repo Z?

---

## 3. PM PRD Review

A product manager reviewing a PRD against the actual codebase state to validate feasibility and scope.

### Single Repo
- Is what I'm proposing already partially built?
- What are the constraints and limitations that affect my PRD scope?
- What data model changes would my PRD require?
- What existing patterns does my PRD need to align with?
- Are there known gotchas that affect feasibility?
- Are there pending design proposals or RFCs that my PRD could conflict with or should align with?

### Multi-Repo
- My PRD touches repo Y and repo Z — what integration constraints exist?
- Is there existing infrastructure between them I can leverage?
- What would the cross-repo data flow look like given existing contracts?

---

## 4. Impact Analysis

Understanding what breaks if a contract, schema, or dependency changes.

### Single Repo
- If I change contract X, what features within this repo are affected?
- If I change the data model, what downstream code within this repo breaks?
- If I remove or deprecate endpoint X, what within this repo depends on it?

### Multi-Repo
- Which repos consume contract X from repo Y?
- What is the blast radius of changing event schema E?
- If repo Y goes down, what other repos are immediately impacted?
- What is the full downstream effect of a breaking change in repo Y?

---

## 5. Shared Library Impact

Understanding the effect of a change to an internal shared package across all consumers.

### Single Repo
- What version of shared library L does this repo use?
- What features depend on shared library L?
- What would break in this repo if library L has a breaking change?

### Multi-Repo
- Which repos use shared library L?
- Which repos are on an outdated version?
- What is the full blast radius of a breaking change in library L across all repos?
- What is the migration effort to upgrade library L across all affected repos?

---

## 6. Dependency / Ownership Audit

Auditing the ownership and dependency structure across the org.

### Single Repo
- Who owns this repo and who is the fallback?
- What is the service's stability/maturity tier — is it experimental, beta, or production-stable (GA)?
- What repos does this repo depend on?
- What repos depend on this repo?
- What external services does this repo depend on?

### Multi-Repo
- What is the full dependency graph across all repos?
- Are there circular dependencies?
- Are there orphaned repos with no owner?
- Which repos have the highest blast radius if they go down?
- What external services are shared across multiple repos?

---

## 7. Cross-Team Communication

Explaining a system to someone outside the team or facilitating inter-team coordination.

### Single Repo
- Explain what this repo does to someone unfamiliar with it.
- What APIs does it expose for external teams?
- What are the integration requirements to use it?
- What is the reliability expectation for this repo?

### Multi-Repo
- How do team A's repos and team B's repos interact?
- What contracts exist at the team boundary?
- Where does team A's responsibility end and team B's begin?
- Who needs to be involved if team B wants to change a contract that team A depends on?

---

## 8. Security / Compliance Audit

Reviewing data handling, trust boundaries, and auth models for security or regulatory requirements.

### Single Repo
- What PII or sensitive data does this repo handle?
- What is the auth model — what roles exist and what can each do?
- What are the trust boundaries — what is accessible without auth?
- What external services receive data from this repo?
- What data is persisted and for how long?

### Multi-Repo
- How does PII flow across repo Y and repo Z?
- Is the communication between repo Y and repo Z authenticated?
- What is the full data lineage for sensitive data across all repos?
- Are there repos receiving PII without a documented auth contract?

---

## 9. Migration Planning

Planning the replacement or decommission of a repo.

### Single Repo
- What does this repo do that needs to be replicated in the new service?
- What APIs does it expose that consumers depend on?
- What data does it own that needs to be migrated?
- What events does it emit that downstream consumers depend on?
- What background jobs run in it?
- What external dependencies does it have that the new service needs?

### Multi-Repo
- Which repos depend on repo Y and what contracts do they use?
- What is the full blast radius of replacing repo Y?
- What would the cutover sequence be to avoid breaking dependents?
- What shared infra does repo Y use that other repos also use?
