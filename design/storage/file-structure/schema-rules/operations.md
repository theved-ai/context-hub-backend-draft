# Schema Rules — operations.md

One file per repo. Replace-mode write.
Read intent: How does this service behave in production?
No front matter — repo identity is in `overview.md`. File is keyed to its repo via directory path.

---

## Structure

Two root sections. Everything else is a sub-section.

```
## Observability & Reliability
### Conventions
### SLOs
### Steady-State Health
### Error Formats
### Failure Modes
### Intermittent Behaviours
### Circuit Breakers
### Data Recovery
### Cross-Repo Monitoring

## Compliance
### Frameworks
### Constraints
### Encryption
### Audit Logging
### Network Security
```

`## Compliance` is a self-contained block. All sub-sections are grouped here so they can move together if an adaptive split fires.

---

## `## Observability & Reliability`

### `### Conventions`

**Format:** metrics table + bullet rules

What this service emits and the instrumentation rules engineers must follow when adding observability.

Metrics emitted:

| Metric Name | Type | Unit | Labels |
|-------------|------|------|--------|
| | | | |

Logging rules:
- {Rule: log format — e.g. "Structured JSON. Required fields: trace_id, span_id, service, level, msg"}
- {Rule: what must not be logged — e.g. "Never log PII fields: email, phone, payment_method"}

Tracing rules:
- {Rule: which operations must be instrumented — e.g. "All inbound HTTP handlers must emit a root span"}
- {Rule: required span attributes — e.g. "Spans must include user_id if authenticated context is present"}

Omit metrics table if no metrics are emitted. Omit rule groups if no conventions have been defined.

---

### `### SLOs`

**Format:** table

Internal service level objectives. SLAs (commitments to external consumers) belong in `overview.md`.

| Metric | Target | Window | Current Status |
|--------|--------|--------|---------------|
| | | | |

`Current Status`: `meeting` | `at-risk` | `breached` | `—` (if not yet measured)

---

### `### Steady-State Health`

**Format:** table

What normal looks like in production. Used by on-call to distinguish noise from signal.

| Metric | Normal Range | Alert Threshold | Dashboard |
|--------|-------------|-----------------|-----------|
| | | | |

`Dashboard`: direct link to the panel, not the dashboard root.

---

### `### Error Formats`

**Format:** table

Response schema and log error patterns emitted by this service.

| Code | Meaning | HTTP Status | Log Pattern |
|------|---------|-------------|-------------|
| | | | |

`Code`: service-specific error code (e.g. `ERR_PAYMENT_DECLINED`), not HTTP status.
`Log Pattern`: the log message string or regex pattern that identifies this error in logs.

---

### `### Failure Modes`

**Format:** table

Known ways this service fails. One row per distinct failure class.

| Failure Mode | Trigger Condition | Runbook | Mitigation |
|-------------|------------------|---------|-----------|
| | | | |

`Runbook`: direct link. Use `—` if no runbook exists yet — do not fabricate a link.
`Mitigation`: what resolves it (restart, rollback, upstream fix, data patch).

---

### `### Intermittent Behaviours`

**Format:** table

Probabilistic or conditional failures that are known but not fully resolved. Distinct from `### Failure Modes` — these do not always reproduce.

| Behaviour | Trigger | Observed Frequency | Workaround |
|-----------|---------|-------------------|------------|
| | | | |

Omit this section if no intermittent behaviours are known.

---

### `### Circuit Breakers`

**Format:** table

What circuit breakers exist and what they protect against.

| Dependency | Open Threshold | Half-Open Timeout | Fallback Behaviour |
|-----------|---------------|------------------|-------------------|
| | | | |

`Fallback Behaviour`: what the service does when the circuit is open (return cached data, return error, skip step).
Omit this section if no circuit breakers are configured.

---

### `### Data Recovery`

**Format:** per-scenario numbered steps

One block per distinct recovery scenario. Use a bold label for each scenario.

**{Scenario name}:**
1. {step}
2. {step}

Omit this section if no recovery procedures have been defined.

---

### `### Cross-Repo Monitoring`

**Format:** table

End-to-end latency expectations and which upstream services to check together during an incident.

| Upstream | Expected P99 Latency | Alert Condition | What to Check First |
|---------|---------------------|-----------------|---------------------|
| | | | |

Omit this section if this service has no runtime upstream dependencies.

---

## `## Compliance`

### `### Frameworks`

**Format:** table

Compliance frameworks that apply to this repo.

| Framework | Scope | Certification Status |
|-----------|-------|---------------------|
| | | |

`Scope`: what aspect of this service is in scope (e.g. "payment data handling", "user PII storage").
`Certification Status`: `certified` | `in-progress` | `planned` | `—`

Omit this section if no compliance frameworks apply.

---

### `### Constraints`

**Format:** bullet rules

Regulatory requirements that constrain design decisions. Written as constraints an agent must respect when generating code or proposals for this repo.

- {Constraint: what must/must not be done — e.g. "User PII must not be written to application logs (GDPR Art. 5)"}
- {Constraint: e.g. "Payment card data must never be stored post-authorization (PCI DSS Req. 3)"}

Omit this section if no compliance constraints affect design.

---

### `### Encryption`

**Format:** table

| Data | At Rest | In Transit |
|------|---------|-----------|
| | | |

`At Rest`: encryption algorithm and key management system (e.g. "AES-256, AWS KMS").
`In Transit`: protocol and version (e.g. "TLS 1.3").

---

### `### Audit Logging`

**Format:** table

Sensitive operations that must be logged for audit trail purposes.

| Operation | Fields Captured | Log Level | Retention |
|-----------|----------------|-----------|-----------|
| | | | |

`Retention`: how long audit logs are retained (e.g. "7 years", "90 days").
Omit this section if no audit logging requirements exist.

---

### `### Network Security`

**Format:** bullet rules

- {Rule: e.g. "All inter-service communication uses mTLS — plaintext connections are rejected"}
- {Rule: e.g. "Service mesh policy: only services in the payments namespace may call this service"}

Omit this section if no network security policies are defined.

---

## Write Triggers

| Signal | Sections Updated |
|--------|-----------------|
| PR merge | Conventions, Error Formats, Circuit Breakers, Failure Modes — if observability or runbook content changed |
| Incident review | Failure Modes, Intermittent Behaviours, Data Recovery |
| SLO review | SLOs, Steady-State Health |
| Compliance audit | All `## Compliance` sub-sections |

