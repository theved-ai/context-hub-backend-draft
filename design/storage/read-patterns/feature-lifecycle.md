# Read Patterns — Feature Lifecycle

All read use cases that arise during the lifecycle of a feature. Each category has two scopes: **single repo** (reads scoped to one repo) and **multi-repo** (reads that span across repo boundaries).

---

## 1. Technical Design Review

Reviewing a proposed technical approach against existing architecture *before* writing code.

### Single Repo
- Does my proposed approach align with the existing architecture?
- Are there patterns or constraints that would invalidate my design before I invest in implementation?
- Has something like this been built before that I should extend vs build fresh?
- What are the data model constraints I need to design around?
- Are there active design proposals or RFCs for this area that my design should align with or could conflict with?

### Multi-Repo
- Does my proposed design respect the existing contracts between repo Y and repo Z?
- Is the communication pattern I'm proposing (sync/async) consistent with how these repos already interact?
- Does my design introduce a new cross-repo dependency that doesn't exist today?

---

## 2. Development

Writing the feature — understanding patterns, conventions, and integration requirements.

### Single Repo
- What architectural patterns and conventions do I follow to build this feature?
- What is the entry point for this type of feature?
- What auth/permission checks do I need to add?
- What does the existing data model look like — fields, types, constraints?
- What events should I emit and what should their payload look like?
- What error format should I return?
- What background jobs or async work does this feature need?
- What observability do I add — what do I log, what metrics do I emit, what tracing is set up?
- Should this be behind a feature flag? Is there a flag system?
- How do I run this locally? What mocks exist for external dependencies?
- What are the migration conventions? How do I write and run a schema migration safely?
- What are the gotchas I should know before writing code?
- Who owns the modules I'm modifying — who should I request review from?

### Multi-Repo
- What contracts do I need to respect in repo Z when building in repo Y?
- What APIs from repo Z does my feature need to call, and what do they expect?
- What events from repo Z does my feature need to consume?
- What is the end-to-end data flow for this feature across repos?
- What shared libraries are available that I should use?

---

## 3. PR Review

Reviewing a PR against existing patterns, contracts, and safety requirements.

### Single Repo
- Does this PR follow the architectural patterns of this repo?
- Are the correct auth/permission checks in place?
- Are data model changes backward compatible with existing schema?
- Is this migration backward compatible — can it run without downtime?
- Are events emitted following the correct schema?
- Are error responses in the correct format?
- Did this PR add appropriate observability for the new behaviour?
- Does this change affect a hot path or introduce an N+1?
- Is there a known gotcha this PR might be triggering?
- Who are the designated reviewers for the modules this PR touches?

### Multi-Repo
- Does this PR break any contracts that other repos depend on?
- Does this PR change any events that downstream repos consume?
- Does this PR introduce a new undocumented dependency on another repo?

---

## 4. QA / Testing

Determining what to test and how to test it.

### Single Repo
- What are the edge cases and gotchas for this feature?
- What auth/permission scenarios need test coverage?
- What error scenarios does the code handle?
- What data model edge cases exist?
- What background job scenarios need testing?
- What is the test environment — what can be tested in CI vs staging vs prod?
- Is there a performance or load test suite? What are the benchmarks for this area?
- Which test areas are known to be flaky or unreliable in CI?
- What should I manually smoke test after deployment?

### Multi-Repo
- What integration scenarios between repo Y and repo Z need coverage?
- What happens when repo Z is unavailable — how does repo Y behave?
- What event-driven flows need end-to-end test coverage?

---

## 5. Deployment / Release

Shipping the feature safely to production.

### Single Repo
- What env vars need to be configured in this environment?
- What external services does this repo depend on at runtime?
- Do migrations run before or after the service deploys? What is the zero-downtime strategy?
- What background jobs need to drain before deployment?
- What health check endpoints exist?
- What infra resources does this repo use — queues, buckets, caches?
- Is there a canary or progressive rollout mechanism? What is the traffic split strategy?
- What metrics and dashboards should I watch during rollout to catch regressions early?
- Before deploying, should I verify any dependent service is healthy first?

### Multi-Repo
- What is the correct deployment order given inter-repo dependencies?
- If I deploy repo Y before repo Z, does it break repo Z in the window between?
- What shared infra needs to be checked or coordinated before deploying?

---

## 6. Observability / Monitoring

Understanding steady-state health after a feature ships.

### Single Repo
- What does steady-state health look like for this service post-deploy?
- What metrics does this service emit and what are normal ranges?
- What alerts are configured and what thresholds trigger them?
- What dashboards exist for this service?
- What does a normal log pattern look like vs an error pattern?

### Multi-Repo
- What is the expected end-to-end latency for a flow that spans repo Y and repo Z?
- If an alert fires on repo Y, which other services should I check simultaneously?
- What shared infrastructure metrics indicate a cross-repo issue vs a single-repo issue?

---

## 7. Incident Debug

Diagnosing an active failure under time pressure.

### Single Repo
- What does this repo do and what are its responsibilities?
- What are the known failure modes?
- What external dependencies could be causing this failure?
- What are the key data flows through this repo?
- What error formats does this repo emit so I can parse logs?
- What gotchas match this failure pattern?
- What background jobs are running that could be involved?
- Is there a runbook for this type of failure?
- What is the escalation path — who do I page if I can't resolve this?

### Multi-Repo
- How do repo Y and repo Z interact — where is the failure boundary?
- What data is supposed to flow between them and in what format?
- Is the failure at the emit side or consume side of an event?
- What shared infra sits between repo Y and repo Z?
- What is the distributed transaction flow and where did it break?

---

## 8. RCA (Root Cause Analysis)

Understanding why a failure happened after it is resolved.

### Single Repo
- Why was this architectural decision made?
- What alternatives were considered and rejected?
- What constraints or tradeoffs led to this design?
- Is this failure a known gotcha that was documented?
- Has this class of failure happened before? What was the previous RCA?
- Was this failure connected to known tech debt that was deferred?

### Multi-Repo
- Why was the integration between repo Y and repo Z designed this way?
- Why is this call synchronous rather than async, or vice versa?
- What historical decisions created the current dependency structure?
