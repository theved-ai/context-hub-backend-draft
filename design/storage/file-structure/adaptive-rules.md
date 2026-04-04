# Storage Layer — Adaptive Rules

Defines when and how the baseline file structure evolves as the org grows.
Every split is triggered by a first principle firing — not by a hardcoded org size or file count.

---

## Rule 1: Feature list outgrows INDEX.md

**Trigger:** `INDEX.md` approaches token budget. Each repo entry carries a feature list — this bloats first as repos accumulate features.

**Principle:** P1 (token budget)

**Split:** Feature list moves out of `INDEX.md` into a per-repo `features/INDEX.md`

```
{repo-slug}/
├── overview.md
├── operations.md
├── decisions.md
└── features/
    ├── INDEX.md          ← feature list for this repo
    └── {feature}.md
```

**Hop count impact:**
- Feature discovery: 2 hops → 3 hops (INDEX.md → features/INDEX.md → feature.md)
- Known-feature fetch: stays 2 hops — path is directly constructible from repo slug + feature slug

---

## Rule 2: INDEX.md outgrows flat repo list

**Trigger:** Repo count hits ~40–50. INDEX.md itself approaches token budget.

**Principle:** P1 (token budget), P4 (shallowest index tree within budget)

**Split:** Domain-level index introduced

```
context-hub/
├── agents.md
├── INDEX.md              ← domain index: {domain} → {domain}/INDEX.md
├── backend/
│   ├── INDEX.md
│   └── {repo-slug}/...
└── frontend/
    ├── INDEX.md
    └── {repo-slug}/...
```

**Hop count impact:** All repo-level reads go from 2 hops to 3 hops.

---

## Rule 3: overview.md ownership section diverges

**Trigger:** Team grows. CODEOWNERS updates become frequent — constantly rewriting `overview.md` for an ownership change that touches nothing else. Or the ownership section alone approaches token budget (large team with module-level ownership across many subsystems).

**Principle:** P12 (change frequency), P14 (change boundary alignment)

**Split:** `ownership.md` carved out of `overview.md`

```
{repo-slug}/
├── overview.md           ← identity + architecture + build + dependency map + version
├── ownership.md          ← module ownership, team structure, escalation paths
├── operations.md
├── decisions.md
└── features/...
```

**Write trigger change:** `overview.md` no longer written on CODEOWNERS updates. `ownership.md` is written on CODEOWNERS updates only.

---

## Rule 4: overview.md build section grows

**Trigger:** CI/CD complexity grows — multiple deployment environments, canary pipelines, complex migration strategies, multi-region rollout. Build section approaches token budget independently.

**Principle:** P1 (token budget), P14 (CI/CD config changes are a distinct signal from architecture changes)

**Split:** `build.md` carved out of `overview.md`

```
{repo-slug}/
├── overview.md           ← identity + architecture + dependency map + version
├── ownership.md
├── build.md              ← CI/CD, deployment, migrations, secrets, feature flags, rollback
├── operations.md
├── decisions.md
└── features/...
```

---

## Rule 5: compliance outgrows operations.md

**Trigger:** Startup hits SOC2, GDPR, HIPAA, or PCI. Compliance section becomes large enough to breach token budget within `operations.md`. Also a distinct read intent — compliance audits read this in isolation from on-call engineers.

**Principle:** P1 (token budget), P2 (compliance reviewer ≠ on-call engineer — distinct reader class)

**Split:** `compliance.md` carved out of `operations.md`

```
{repo-slug}/
├── overview.md
├── ownership.md
├── build.md
├── operations.md         ← prod behavior, SLOs, runbooks, failure modes, circuit breakers
├── compliance.md         ← frameworks, constraints, encryption, audit logging, network policy
├── decisions.md
└── features/...
```

---

## Rule 6: decisions.md incident history diverges

**Trigger:** Incident frequency is high enough that RCA history dominates `decisions.md`. ADR readers and incident reviewers are distinct reader classes with no overlap.

**Principle:** P2 (distinct read intent), P14 (incidents written post-RCA; ADRs written on PR merge — different write boundaries)

**Split:** `incidents.md` carved out of `decisions.md`

```
{repo-slug}/
├── ...
├── decisions.md          ← append-only: ADR log only
└── incidents.md          ← append-only: RCA history, action items, monitoring gaps
```

---

## Rule 7: feature file approaches token budget

**Trigger:** A large feature (e.g., payments spanning checkout, refunds, subscriptions) causes its feature file to approach token budget.

**Principle:** P1 (token budget), P4 (introduce index level only when budget forces it)

**Split:** Feature becomes a directory with sub-feature files. Small features stay flat — mixed depth within `features/` is expected and correct.

```
features/
├── INDEX.md
├── auth.md               ← small features stay flat
└── payments/
    ├── checkout.md
    ├── refunds.md
    └── subscriptions.md
```

---

## Composite Picture — Medium Startup

After several triggers have fired:

```
context-hub/
├── agents.md
├── INDEX.md
└── {repo-slug}/
    ├── overview.md        ← identity + architecture + dependency map + version
    ├── ownership.md       ← Rule 3
    ├── build.md           ← Rule 4
    ├── operations.md
    ├── compliance.md      ← Rule 5
    ├── decisions.md
    ├── incidents.md       ← Rule 6
    └── features/
        ├── INDEX.md       ← Rule 1
        ├── auth.md
        └── payments/      ← Rule 7
            ├── checkout.md
            ├── refunds.md
            └── subscriptions.md
```

---

## Trigger Summary

| Rule | File | Trigger | Principle |
|------|------|---------|-----------|
| 1 | `INDEX.md` | Feature list per repo bloats | P1 |
| 2 | `INDEX.md` | Repo count ~40–50 | P1, P4 |
| 3 | `overview.md` | CODEOWNERS change frequency diverges | P12, P14 |
| 4 | `overview.md` | Build section approaches token budget | P1, P14 |
| 5 | `operations.md` | Compliance section approaches token budget | P1, P2 |
| 6 | `decisions.md` | Incident volume dominates file | P2, P14 |
| 7 | `features/{feature}.md` | Single feature approaches token budget | P1, P4 |
