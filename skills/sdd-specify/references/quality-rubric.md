# Quality Rubric & Reference — `sdd-specify`

Use this reference during Phase 2 (validating Human-Authored Points 1–5), Phase 3 (drafting Technical Points 6–11), and Phase 4 (grading all 13 points).

## 1. Ambiguity Smell Words (Flag Unless Quantified)
Flag any occurrence in Points 1–5 (and verify precision in Points 6–11):
- **English:** `fast`, `quick`, `secure`, `scalable`, `user-friendly`, `intuitive`, `soon`, `easy`, `robust`, `appropriate`, `optimal`, `efficient`, `seamless`, `etc.`, `as needed`, `and/or`, `handle properly`.
- **Indonesian:** `cepat`, `aman`, `mudah`, `nyaman`, `sesuai`, `optimal`, `stabil`, `segera`, `dll.`, `seperlunya`, `dengan baik`.

Replace vague words with measurable criteria (e.g., `p95 < 250 ms at 200 rps`, `HTTP 403 for non-owner`, `returns [] with HTTP 200`).

---

## 2. Good vs. Bad Examples per Point

| Point | Bad (Fails Gate) | Good (Passes Gate) |
|---|---|---|
| **1. Business Requirement** | "Users want an order status endpoint." | "Support agents spend ~120 hrs/month checking DB manually because orders have no status lookup API. `FR-01`: expose read-only order status by ID." |
| **2. Goals** | "Improve customer experience." | "`G-01`: Reduce support lookup tickets from 450/mo (baseline) to < 100/mo within 30 days of launch." |
| **3. Out of Scope** | *(empty)* | "No status mutation/cancel endpoint; no webhook notifications; no bulk order lookup." |
| **4. Constraints** | "Must be fast and secure." | "Must ship before 2026-06-30; `NFR-01`: `p95 < 200 ms` at `300 rps`; reuse existing JWT middleware." |
| **5. Definition of Done** | "Endpoint works and tests pass." | "`AC-01`: Given an authenticated owner of order `O1`, when `GET /orders/O1/status` is called, then return `200` with `{id, status, updated_at}` (traces to `FR-01`)." |
| **6. Technical Solution** | "Add a route and query the DB." | Sequence diagram + JSON contract + error table (`400`, `401`, `403`, `404`, `500`) + empty/null handling + justification for any new package. |
| **6a. Security & Compliance** | "Standard auth." | "JWT required; `order.user_id == token.sub` OR role `support_read`. No PII fields returned. Audited in access log." |
| **6b. Decision Record** | "We will query PostgreSQL directly." | Table comparing Option A (direct indexed read — chosen for strong consistency) vs Option B (Redis cache — rejected due to stale status risk & extra infra). |
| **7. Database Impact** | "Add index to orders." | "Add `CREATE INDEX CONCURRENTLY idx_orders_user_status ON orders(user_id, status)`. Zero write lock, idempotent via `IF NOT EXISTS`, downtime `0s`." |
| **8. Code Impact** | "Modify `order_service.go`." | "`OrderService.GetStatus` (`internal/order/service.go:88`) + route (`internal/http/routes.go:42`). Callers verified: `fulfillment_svc` (`internal/fulfillment/sync.go:114`)." |
| **9. Testing & Regression** | "Add unit tests." | "`AC-01` → contract test `internal/http/orders_test.go`; regression checklist covers checkout & billing flows; sign-off by `@qa-lead`." |
| **10. Backward Compatibility & Rollback** | "Revert commit if broken." | "Non-breaking additive endpoint. Rollback if `5xx > 1%` or `p95 > 500ms` for 5m; decision owner: `@oncall-lead`; disable flag `order_status_v1` immediately." |
| **11. Deployment & Migration** | "Deploy to prod." | "1) Run concurrent index migration, 2) deploy code behind `order_status_v1=false`, 3) ramp `1% → 10% → 100%` (stop if `5xx > 0.5%`). Monitor dashboard `orders-api-slo`." |

---

## 3. Spec-Type Adjustments (`Type`)

All 13 headings stay present so validation remains consistent, but depth adjusts by type:

| Type | Required Full Detail | Allowed `N/A` (with explicit justification) |
|---|---|---|
| `feature` | All 13 points | Point 7 only if no DB changes; Point 6a only with explicit `N/A — no security impact.` + reason |
| `bugfix` | Points 1, 3, 5 (repro + fix AC), 6 (root cause & fix), 8 (callers), 9 (regression test), 10 | Point 2 (may use bug-resolution KPI), Point 6b (if single obvious fix), Point 7 & 11 (if no schema/flag needed) |
| `refactor` | Points 1, 2 (measurable maintainability/perf goal), 3, 5 (behavior-parity AC), 6, 6b, 8 (full blast radius), 9 (regression), 10 | Point 6a & 7 if strictly internal with zero security/DB change |
| `spike` | Points 1, 2 (questions to answer), 3 (no prod code), 4 (timebox), 5 (deliverable artifact) | Points 6a, 7, 8, 9, 10, 11 marked `N/A — spike (no production change)` |

---

## 4. Edge-Case & Completeness Checklist
Before grading Points 5, 6, and 6a as `Pass`, verify:
- Every write operation specifies validation errors, conflict/idempotency behavior, and partial-failure handling.
- Every read/list operation specifies empty-state, null/missing fields, and pagination/limit behavior.
- Every new or changed endpoint/action has an explicit authorization rule (who can vs. cannot call it).
- Every `FR` traces to ≥1 `AC` in Point 5, and every `AC` traces to ≥1 test in Point 9.
- Zero `[AI-Suggested — Verify]` markers remain before approval.
