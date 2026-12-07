# Spec: `<PARENT-TICKET-ID>` — `<STORY / FEATURE NAME>`

> **Jira Level:** `Story / Parent Ticket` *(Sub-tasks are broken down later via `/sdd-task`)*
> **Type:** `feature | bugfix | refactor | spike`
> **Status:** `Draft | In Review | Approved | Task Breakdown | In Implementation | Deployed | Done`
> **Author:** `<HUMAN AUTHOR>`
> **Priority:** `P0 | P1 | P2` | **Deadline:** `<DATE or None>`
> **Updated:** `<DATE>`

<!--
OWNERSHIP RULES:
- Points 1–5: Human-Authored Core. AI asks questions and checks quality, but must NOT write or modify Points 1–5.
- Points 6–11: AI may analyze the codebase and draft suggestions tagged `[AI-Suggested — Verify]`.
- Approval Gate: Remove all `[AI-Suggested — Verify]` tags only after human review, confirm decisions in 6a/6b/10/11, and have a human set Status to `Approved`.
-->

---

# Part I — Human-Authored Core (Points 1–5)

## 1. Business Requirement
Describe the problem today, who experiences it, and its measurable impact (time, cost, risk).

**Functional Requirements**

| ID | Requirement | Traces to (Point 5) |
|---|---|---|
| FR-01 | `<what the system must do>` | AC-01 |

## 2. Goals

| ID | Goal | Metric | Baseline | Target |
|---|---|---|---|---|
| G-01 | `<expected outcome>` | `<measurable metric>` | `<current value>` | `<target value + unit>` |

## 3. Out of Scope (Non-Goals)
Explicit boundaries on what will **not** be built in this ticket to prevent scope creep:
- `<item explicitly out of scope>`

## 4. Constraints
System, timeline, compatibility, regulatory, or resource limits:
- `<specific constraint>`

**Non-Functional Requirements (Numeric)**

| ID | Category | Requirement (with number and unit) |
|---|---|---|
| NFR-01 | Performance | `p95 < <N> ms at <N> rps` |
| NFR-02 | Availability / Reliability | `<N>%` |

## 5. Definition of Done (Acceptance Criteria)
Checkable pass/fail criteria using **Given/When/Then** (or **EARS**: *When/If/While ... the system shall ...*). Every `FR` and `NFR` must trace to at least one `AC`.

| ID | Given / Condition | When / Trigger | Then / Observable Result | Traces to |
|---|---|---|---|---|
| AC-01 | `<precondition>` | `<action>` | `<verifiable pass/fail result>` | FR-01 |

---

# Part II — Codebase-Analyzed Technical Spec (Points 6–11)
> AI may draft this part from targeted codebase reads using the tag `[AI-Suggested — Verify]`. Human must review, decide on Points **6a, 6b, 10, 11**, and remove `[AI-Suggested — Verify]` before approval.

## 6. Technical Solution
- **Sequence / Data-Flow Sketch** (ASCII or Mermaid):
  ```text
  <client → handler → service → storage / downstream>
  ```
- **API / Interface Contract** (request/response shapes):
  ```json
  {}
  ```
- **Error Status & Edge-Case Table:**

| Status / Case | Condition | Response / System Behavior |
|---|---|---|
| 400 | `<invalid input>` | `<error shape>` |
| Empty / Null | `<no records or missing optional field>` | `<expected behavior>` |

- **State Transitions (if stateful):** `<State A -> State B on Event X; or N/A>`
- **New Dependencies (with justification):** `<package + why, or None>`

### 6a. Security & Compliance
> **Human Decision Required**
- **Authn / Authz & Permission Matrix:** `<role/caller → allowed actions>`
- **PII / Secrets Handling:** `<what PII/secrets are touched and how protected>`
- **Compliance Impact:** `<policy/regulation or None>`
- *Or state explicitly:* `N/A — no security impact. (Reason: <reason>)`

### 6b. Decision Record
> **Human Decision Required** — list at least 2 options for non-trivial technical decisions.

| Option | Pros | Cons | Decision (Human-Confirmed) |
|---|---|---|---|
| `<Option A>` | | | `Chosen / Rejected — reason: <why>` |
| `<Option B>` | | | `Chosen / Rejected — reason: <why>` |

## 7. Database Impact Changes
- **Tables / Columns Changed:** `<table.column or N/A>`
- **Indexes & Table Locks:** `<index definition, online/concurrent lock behavior>`
- **Migration / Backfill Steps:** `<step-by-step>`
- **Idempotency:** `<how re-running migration is safe>`
- **Estimated Downtime Window:** `<e.g., 0s online / <N> minutes>`

## 8. Code Impact
Every claim about existing code MUST cite `file:line`. Unverified items MUST be marked `assumed — verify`.

| Module / Symbol / Endpoint | `file:line` | Planned Change | Callers / Blast Radius (`file:line`) |
|---|---|---|---|
| `<symbol>` | `<path:line>` | `<change>` | `<caller path:line>` |

- **Legacy Risks Checked:** `<N+1 queries, hidden callers, shared state, deprecated paths>`

## 9. Testing & Regression Strategy

| AC / FR / NFR | Test Type & Location | Verification Notes |
|---|---|---|
| AC-01 | `<unit / contract / integration / e2e> — <path>` | `<what it proves>` |

- **Smoke / Manual Regression Checklist** (existing behavior that must stay unbroken):
  - [ ] `<existing critical flow>`
- **Regression Sign-off Owner:** `<NAME>`

## 10. Backward Compatibility & Rollback Plan
> **Human Decision Required**
- **Backward Compatibility Impact:** `<breaking vs non-breaking for existing clients/callers>`
- **Rollback Trigger Criteria (Numeric):** `<e.g., 5xx > 1% or p95 > 500ms for 5m>`
- **Rollback Decision Owner:** `<NAME / ROLE>`
- **Rollback Steps & Partial-Failure Handling:** `<how to revert safely and handle in-flight/partial writes>`

## 11. Deployment & Migration Strategy
> **Human Decision Required**
- **Feature Toggle / Flag:** `<flag name & default state, or N/A>`
- **Release Sequence & Canary / Ramp Plan:** `<e.g., migrate DB → deploy code → 1% → 10% → 100%, with stop condition per step>`
- **Data Seeding / Backfill Order:** `<order or N/A>`
- **Observability Signals (Healthy Deployment):** `<logs, metrics, dashboards, alerts>`

---

## Open Questions

| ID | Question | Owner | Due | Status |
|---|---|---|---|---|
| Q-01 | `<unresolved question>` | `<NAME>` | `<DATE>` | `Open | Resolved` |

## Assumptions

| ID | Assumption | Verify By | Status |
|---|---|---|---|
| A-01 | `<assumption>` | `<NAME / DATE>` | `assumed — verify` |

## AI Agent Advisor *(Optional)*
> Non-binding AI recommendations outside the 13 points. Must not alter or replace accepted requirements above.

- **Recommendation:**
- **Rationale / Risk:**
- **Human Decision:** `Not yet reviewed`

---

## Human Verification & Review Record

### Pre-Approval Gate Checklist
- [ ] Points 1–5 authored and confirmed by human
- [ ] All `[AI-Suggested — Verify]` tags reviewed and removed from Points 6–11
- [ ] Human decisions finalized in Points 6a, 6b, 10, and 11
- [ ] All `FR` → `AC` → Test traceability links complete
- [ ] No unowned `<...>` placeholders or unacknowledged Open Risks

| Point | Grade (`Pass / Fail / Insufficient`) | Notes |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |
| 6a | | |
| 6b | | |
| 7 | | |
| 8 | | |
| 9 | | |
| 10 | | |
| 11 | | |

**Open Risks:** `<none or list>`
**Approved by:** `<HUMAN APPROVER>` | **Date:** `<DATE>`
