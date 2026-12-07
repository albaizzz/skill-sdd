---
name: sdd-task
description: >
  Hybrid Jira Sub-task breakdown and validation against an approved Parent Story/Ticket
  13-point specification (docs/specs/<ticket-id>.md). After human spec approval, AI may
  propose ordered Jira Sub-tasks in docs/tasks/<ticket-id>.md tagged [AI-Suggested — Verify]
  or validate a human-authored sub-task plan read-only. Executes one sub-task at a time only
  after explicit human approval.
---

# SKILL: sdd-task

## Core Purpose
Break an **Approved** Parent Story/Ticket specification (`docs/specs/<ticket-id>.md`) into ordered, verifiable **Jira Sub-tasks** (`docs/tasks/<ticket-id>.md`) while keeping final control with the human engineer.

- **Jira Hierarchy:**
  - `docs/specs/<ticket-id>.md` (`sdd-specify`) = **Jira Story / Parent Ticket** (e.g., `ORD-100`).
  - `docs/tasks/<ticket-id>.md` (`sdd-task`) = **Jira Sub-task Plan** under that parent ticket, where each item (`ST1`, `ST2`, …) maps 1-to-1 to a Jira Sub-task (e.g., `ORD-101`, `ORD-102`, or `TBD` until created in Jira).
- **AI-Suggested Sub-task Breakdown (when no plan exists yet):** AI analyzes the approved spec and codebase, then drafts ordered Jira Sub-tasks tagged **`[AI-Suggested — Verify]`** (using `TBD` for `Jira Sub-task Key` unless the user supplies existing Jira keys — **AI never invents Jira keys**).
- **Read-Only Validation (when a human already authored the plan):** AI validates the existing sub-task plan against the approved spec and reports gaps without silently editing human-written items.
- **Human Approval Before Coding:** AI never approves a sub-task plan and never implements code until the human reviews, removes `[AI-Suggested — Verify]`, and explicitly approves the plan.

## Preconditions (Hard Gate)
Before proposing, validating, or executing any sub-task, verify all 4 conditions:
1. The project `sdd-foundation-gate` has passed.
2. `docs/specs/<ticket-id>.md` exists.
3. The parent spec has explicit human-approved status (`Status: Approved` with `Approved by` filled). Never infer approval from a complete-looking draft.
4. Zero `[AI-Suggested — Verify]` markers remain in the parent spec.

If any precondition fails, **stop and report it**. Do not draft a sub-task plan or write implementation code.

## Mode A — Propose Hybrid Jira Sub-task Breakdown (Default when `docs/tasks/<ticket-id>.md` does not exist)
1. Read `docs/specs/<ticket-id>.md` (especially Points 3, 5, 6, 7, 8, 9, 10, 11) and perform targeted codebase reads to confirm current `file:line` references.
2. Ask the user (optional, 1 quick prompt if not already given) whether Jira Sub-task keys already exist or should be marked `TBD` for creation in Jira after approval. Never fabricate Jira keys.
3. Create `docs/tasks/<ticket-id>.md` from `templates/TASKS.md` with `Status: Draft` and every proposed sub-task clearly tagged **`[AI-Suggested — Verify]`**.
4. Ensure each sub-task satisfies:
   - **Jira Sub-task readiness:** concise Jira-ready summary, `Jira Sub-task Key` (user-supplied or `TBD`), `Layer` (`DB | BE | FE | QA | Infra | Docs`), optional `Owner`, and self-contained description + DoD.
   - **Strict scope:** every sub-task traces to specific `FR`/`NFR`/`AC` IDs and spec points; zero sub-tasks touch Point 3 (Out of Scope / Non-Goals) or introduce unapproved design changes.
   - **Small, atomic, ordered sub-tasks:** explicit dependency graph (`Depends On`), acyclic order, and clear blast-radius sequencing (e.g., DB migration → domain/service → API/UI → tests/regression).
   - **Accurate citations:** every target file and symbol cites `file:line` (or `new file` / `assumed — verify`).
   - **Observable DoD:** every sub-task has checkable pass/fail Definition of Done and concrete verification commands/tests mapped to Point 9.
5. Present a concise summary in chat asking the human to:
   - Review, split, merge, reorder, or edit any Jira Sub-task.
   - Fill in `Jira Sub-task Key` / `Owner` (if creating or linking tickets in Jira).
   - Remove `[AI-Suggested — Verify]` tags once verified.
   - Explicitly approve the plan (`Status: Approved` + `Approved by` + `Date`).

## Mode B — Validate Existing Sub-task Plan (When `docs/tasks/<ticket-id>.md` already exists)
Do **not** silently rewrite human-authored sub-tasks. Read the approved parent spec and `docs/tasks/<ticket-id>.md`, then check each sub-task for:
- In-scope alignment and traceability to `FR`/`NFR`/`AC` and spec points.
- Accurate target files/symbols (`file:line` or `assumed — verify`).
- Valid, complete, acyclic dependencies.
- Checkable pass/fail Definition of Done and coverage of Point 9 regression/contract tests.
- Absence of unverified `[AI-Suggested — Verify]` markers before approval.

Return a validation table grading each sub-task `Pass`, `Fail`, or `Insufficient` with concrete gaps and questions.

## Approval and Execution
- **Never self-approve:** Wait for explicit human approval (`Status: Approved` and zero `[AI-Suggested — Verify]` markers remaining) AND an explicit request to implement.
- **One sub-task at a time:** Execute sub-tasks strictly in dependency order (`ST1`, then `ST2`, … — or by the user-specified Jira Sub-task key).
- **Verify per sub-task:** Run the sub-task's verification steps and check every DoD item before moving to the next sub-task. Never declare Done with failing checks.
- **No silent deviation:** If implementation uncovers a required spec or sub-task change, **stop immediately** and ask the human to update and re-approve the spec/plan.
- **Report transparently:** After each sub-task, report changed files (`file:line`), verification command outputs (pass/fail), and any blocker.

## Reference
- Jira Sub-task plan template: `templates/TASKS.md`
- Parent Story/Ticket specification workflow: `sdd-specify`
- Foundation gate: `sdd-foundation-gate`
