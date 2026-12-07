---
name: sdd-specify
description: >
  Guides developers and product owners through a Hybrid 13-point feature specification
  (docs/specs/<ticket-id>.md). The user defines Ticket ID and authors Points 1-5
  (Business Requirement, Goals, Out of Scope, Constraints, Definition of Done).
  AI validates Points 1-5, analyzes the codebase, and drafts [AI-Suggested — Verify]
  proposals for technical Points 6-11 for human verification and approval before sdd-task.
---

# SKILL: sdd-specify

## Core Purpose
Make human-owned specifications practical without sacrificing technical rigor.

- **Human owns Intake + Points 1–5 (Business & Scope Core):** The developer or product owner decides the Ticket ID and authors Points 1–5. AI guides with questions and checks quality/ambiguity, but **never invents, rewrites, or silently edits Points 1–5**.
- **AI analyzes codebase & drafts Points 6–11 (Technical Spec):** Once Points 1–5 pass the quality bar, AI performs targeted codebase reads and drafts concrete, `file:line`-cited proposals for Points 6–11 tagged with **`[AI-Suggested — Verify]`**.
- **Human decides & approves:** Decisions in Points **6a, 6b, 10, and 11** require explicit human choice. A spec **cannot be Approved** while any `[AI-Suggested — Verify]` tag or unresolved open decision remains. Only a human approves the spec.

## Trigger Keywords
- `/sdd-specify`, `sdd-specify`, `spec-writer`, `new feature`, `draft spec`, `tulis spec`, `buat spec`, `spec review`, `13 points`

## The Hybrid SDD Lifecycle
```text
Foundation Gate → Intake → Human-Authored Core (Points 1–5)
  → AI Codebase Analysis & Draft (Points 6–11 [AI-Suggested — Verify])
  → Human Verification & Approval → Hybrid Task Breakdown (/sdd-task)
  → Human Task Approval → AI Implementation → Verification → Done
```

---

## PHASE 0 — Foundation Gate (Prerequisite)
Run the Foundation Audit from `sdd-foundation-gate` first (`PRD.md`, `ARCHITECTURE.md`, `DESIGN_SYSTEM.md` [or `N/A — no UI`], `README.md`, `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`).
- **PASS** → proceed to Phase 1.
- **BLOCK** → stop immediately. Say: *"Spec authoring is blocked. Run `sdd-foundation-gate` first."* List the missing or empty files.

---

## PHASE 1 — Intake (User-Defined Jira Story / Parent Ticket)
`sdd-specify` operates at the **Jira Story / Parent Ticket** level and does **not** break down implementation sub-tasks (sub-task breakdown belongs to `/sdd-task` after spec approval).

Ask the user for the following in one concise form (do not invent a Ticket ID or name):

1. **Parent Ticket ID (Jira Story / Ticket Key)** — defined by the user (e.g., `ORD-100`, `PAY-088`). Never fabricate one.
2. **Story / Feature Name** — concise title for `docs/specs/<ticket-id>.md`.
3. **Spec Type** — `feature | bugfix | refactor | spike`.
4. **Priority & Deadline** — `P0 | P1 | P2` and target date (or `None`).
5. **Affected Area (optional)** — suspected modules, services, endpoints, or an existing draft spec path.

If `docs/specs/<ticket-id>.md` does not exist, offer to scaffold it from `templates/SPEC.md` with only the header filled and blank guided placeholders for Points 1–5. If it already exists, read it first without overwriting human-authored sections.

---

## PHASE 2 — Human-Authored Core (Points 1–5, Required)
Walk the user through **Points 1–5** (either in one structured prompt or section-by-section, depending on how complete their initial input is). **AI must never author or overwrite Points 1–5 on the user's behalf.**

| Point | Guiding Question | Quality Bar (Pass Criteria) |
|---|---|---|
| **1. Business Requirement** | What problem exists today, who feels it, and what is the cost (time, money, risk)? What must the system do (`FR-01`, …)? | Names a concrete user/system and measurable problem/cost. Lists functional requirements with stable IDs (`FR-01`, …). *"Users want it"* fails. |
| **2. Goals** | How will we know this succeeded, and by how much? | Each goal (`G-01`, …) has a metric, baseline, and measurable target with unit. |
| **3. Out of Scope (Non-Goals)** | What related or tempting work is explicitly NOT in this ticket? | At least one concrete exclusion to prevent scope creep (empty fails for anything larger than a trivial fix). |
| **4. Constraints** | What system, timeline, compatibility, regulatory, or NFR limits apply? | Specific limits + numeric NFRs (`NFR-01`, …) with units (e.g., `p95 < 300 ms at 500 rps`, `99.9%`). *"Must be fast"* fails. |
| **5. Definition of Done** | What observable pass/fail criteria prove this ticket is complete? | Testable pass/fail Acceptance Criteria (`AC-01`, …) in **Given/When/Then** or **EARS** (*When/If/While ... the system shall ...*), tracing back to every `FR` and `NFR`. |

### Rules for Phase 2
- **Iteration cap:** Ask at most **2–3 focused follow-up rounds** for Points 1–5. If something remains unknown, suggest recording it in `Open Questions` or `Assumptions` (`assumed — verify`) with an owner and due date.
- **Ambiguity Check (mandatory before Phase 3):** Flag vague terms unless quantified or defined:
  `fast`, `cepat`, `secure`, `aman`, `scalable`, `user-friendly`, `soon`, `easy`, `mudah`, `robust`, `appropriate`, `sesuai`, `optimal`, `etc.`, `dll.`, `as needed`, `and/or`.
  Also flag:
  - Any `FR` without at least one tracing `AC`.
  - Missing failure/error outcome for write operations.
  - Missing empty/null state for list or detail views.
  - Unowned `Open Questions`.
- **No silent edits:** Report gaps and suggested clarifications in chat. Let the human confirm or edit Points 1–5 before moving to Phase 3.
- For Good vs. Bad examples and per-type rules (`feature | bugfix | refactor | spike`), consult `references/quality-rubric.md`.

---

## PHASE 3 — AI Codebase Analysis & Technical Draft (Points 6–11)
Run Phase 3 **only after Points 1–5 pass the quality bar** (or unresolved items are explicitly logged in `Open Questions` / `Assumptions` by the user).

### Step 3.1 — Targeted Codebase Analysis (Read-Only First)
Protect context budget: start from foundation docs (`ARCHITECTURE.md`, `AGENTS.md`), entry points, route/controller indexes, and the user's module pointers, then trace the call graph outward.
- Verify every file path, symbol, line number (`file:line`), database schema/migration, existing test suite, and **all callers (blast radius)**.
- **Never invent** module names, function names, table names, or line numbers. Mark anything unverified as `assumed — verify`.

### Step 3.2 — Draft Points 6–11 with `[AI-Suggested — Verify]`
Populate Points **6, 6a, 6b, 7, 8, 9, 10, 11** in `docs/specs/<ticket-id>.md` **without modifying Points 1–5**. Every AI-drafted section or row MUST carry the explicit marker **`[AI-Suggested — Verify]`**.

| Point | What AI Analyzes & Drafts | What Human MUST Decide / Verify |
|---|---|---|
| **6. Technical Solution** | Architecture/sequence flow sketch (ASCII or Mermaid), API/interface contracts (request/response shape, error status table), edge cases / state transitions, and any new dependencies with justification. | Verify design matches intent, edge cases, and team conventions. |
| **6a. Security & Compliance** | Authz/authn observations from code, permission matrix, PII/secret touchpoints, or candidate `N/A — no security impact.` with reason. | **Mandatory human decision:** confirm authz rules, PII/compliance posture, or sign off on `N/A`. |
| **6b. Decision Record** | Present at least **2 concrete alternatives** (`Option \| Pros \| Cons \| Decision`) for every non-trivial technical choice. | **Mandatory human decision:** choose the winning option and state why alternatives are rejected. |
| **7. Database Impact Changes** | Tables/columns affected, new indexes, table lock risks, migration/backfill steps, idempotency, downtime estimate (or `N/A` if no DB change). | Confirm schema, lock safety, and acceptable downtime window. |
| **8. Code Impact** | Verified `file:line` for every modified module/service/endpoint + **blast radius** (every caller with `file:line`). Focus on legacy risks: N+1 queries, hidden callers, tight coupling. | Confirm blast radius and whether affected callers stay backward-compatible. |
| **9. Testing & Regression Strategy** | Traceability table mapping every `AC` / `FR` → concrete test (unit/contract/e2e + path), plus smoke/manual regression checklist for legacy areas. | Confirm test scope and assign **regression sign-off owner**. |
| **10. Backward Compatibility & Rollback Plan** | Detect breaking changes for existing clients, propose numeric rollback triggers (error rate / p95 / SLA) and partial-failure handling. | **Mandatory human decision:** confirm numeric rollback threshold and **who decides** rollback. |
| **11. Deployment & Migration Strategy** | Feature flag proposal, release sequence, canary/ramp plan (`1% → 10% → 100%` + stop conditions), data seeding, and observability signals (logs, metrics, alerts). | **Mandatory human decision:** confirm release order, flag strategy, and rollout owner. |

After writing the `[AI-Suggested — Verify]` draft for Points 6–11, present a concise **Human Decision Checklist** in chat listing:
1. Every `[AI-Suggested — Verify]` section that needs review.
2. Specific decisions required from the human in Points **6a, 6b, 10, and 11**.
3. Any `assumed — verify` items or legacy risks discovered in the codebase.

---

## PHASE 4 — Human Verification, Socratic Review & Approval Gate
When the user returns after reviewing/editing the spec (or requests a formal review):

1. **Grade all 13 points** (`Pass / Fail / Insufficient`) using `references/quality-rubric.md` and report findings in chat (and optionally record AI-only recommendations in the `## AI Agent Advisor` appendix if requested).
2. **Socratic Review (Devil's Advocate):** Challenge remaining gaps or legacy risks (max **3 Socratic rounds**).
3. **Hard Verification Gate — block `Approved` if ANY of the following is true:**
   - Any `[AI-Suggested — Verify]` marker still remains in Points 6–11.
   - Any mandatory human decision in Points **6a, 6b, 10, or 11** is missing or still marked undecided.
   - Any of the 13 points is graded `Fail` or `Insufficient`.
   - Any `<...>` template placeholder remains (except explicitly owned `TBD` items with owner + due date).
   - Traceability is broken (any `FR` has no `AC`, or any `AC` has no mapped test in Point 9).
   - Any **Open Risk** is unacknowledged by the human approver.
4. **Human Approval Only:** Only the human approver may change `Status` to `Approved` and fill `Approved by` + `Date`. AI **never** sets `Status: Approved`.

---

## PHASE 5 — Handoff to `/sdd-task`
Once the human explicitly approves `docs/specs/<ticket-id>.md`:
- Confirm the parent story/ticket spec is `Approved` and free of `[AI-Suggested — Verify]` tags.
- Hand off to **`/sdd-task`** (`skills/sdd-task/SKILL.md`) to break down the approved spec into ordered **Jira Sub-tasks** in `docs/tasks/<ticket-id>.md`.
- Do not break down Jira Sub-tasks or write implementation code inside `sdd-specify`.

---

## Spec Lifecycle & Metrics
- **Lifecycle:** `Draft → In Review → Approved → Task Breakdown → In Implementation → Deployed → Done`
- **Location:** `docs/specs/<ticket-id>.md` (version-controlled).
- **Process Metrics (optional per ticket):** time to spec, Socratic rounds used, rework rate, defect leak.

## Hard Rules
- **Never skip `sdd-foundation-gate`.**
- **Never invent a Ticket ID, symbol, file path, line number, metric, or owner.**
- **Never author, rewrite, or silently modify Points 1–5** — Points 1–5 belong strictly to the human.
- **Always tag AI-drafted content in Points 6–11 with `[AI-Suggested — Verify]`** and never remove that tag on the human's behalf unless the human explicitly confirms each verified point.
- **Never self-approve** a spec or transition its status to `Approved`.
- **Never implement code** from `sdd-specify`; always hand off to `sdd-task`.

## Reference
- Spec template: `templates/SPEC.md`
- Quality rubric, Good vs. Bad examples & spec-type guide: `references/quality-rubric.md`
- Foundation gate: `sdd-foundation-gate`
- Task breakdown & validation: `sdd-task`
