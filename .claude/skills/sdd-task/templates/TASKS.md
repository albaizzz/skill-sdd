# Jira Sub-task Plan: `<PARENT-TICKET-ID>` — `<STORY / FEATURE NAME>`

> **Parent Ticket / Jira Story:** `<PARENT-TICKET-ID>`
> **Spec:** `docs/specs/<parent-ticket-id>.md` (must be human-approved, zero `[AI-Suggested — Verify]` markers)
> **Owner:** `<HUMAN OWNER>`
> **Status:** `Draft | In Review | Approved | In Implementation | Done`
> **Updated:** `<DATE>`

<!--
OWNERSHIP & JIRA RULES:
- This file maps 1 approved Parent Story/Ticket spec into ordered Jira Sub-tasks (`ST1`, `ST2`, ...).
- AI may propose an initial sub-task breakdown tagged `[AI-Suggested — Verify]` from an Approved spec.
- AI must NEVER invent Jira Sub-task keys; leave `TBD` until the human supplies or creates the Jira Sub-task.
- Human reviews, edits if needed, removes `[AI-Suggested — Verify]` markers, and sets Status to `Approved` before any code is written.
- AI must not silently edit human-verified sub-tasks or deviate from the approved spec.
-->

## Sub-task Execution Order

| # | Sub-task ID | Jira Sub-task Key | Layer | Summary (Jira Title) | Target Files (`file:line`) | Depends On | Spec / AC Trace | Owner | Verification State |
|---|---|---|---|---|---|---|---|---|---|
| 1 | ST1 | `<SUBTASK-KEY or TBD>` | `<DB\|BE\|FE\|QA\|Infra>` | `<concise Jira sub-task title>` | `<path:line or new file>` | — | `FR-01 / AC-01` | `<NAME or TBD>` | `[AI-Suggested — Verify]` |

## Jira Sub-task Details

### ST1 — `<JIRA SUB-TASK TITLE>` `[AI-Suggested — Verify]`
- **Jira Sub-task Key:** `<SUBTASK-KEY or TBD>`
- **Parent Ticket:** `<PARENT-TICKET-ID>`
- **Layer:** `<DB | BE | FE | QA | Infra | Docs>`
- **Owner:** `<NAME or TBD>`
- **Description (Jira-ready):** `<concrete implementation step strictly within approved spec scope>`
- **Target files and symbols:** `<path:line or new file>`
- **Depends on:** `None`
- **Spec requirements & points covered:** `<FR-01, AC-01, Point 6 / 8>`
- **Definition of Done:**
  - [ ] `<observable pass/fail criterion>`
- **Verification:** `<exact test/lint/build command or manual check>`

## Pre-Execution Approval Gate
- [ ] Parent spec `docs/specs/<parent-ticket-id>.md` is `Approved`
- [ ] All Jira Sub-tasks reviewed by human and `[AI-Suggested — Verify]` markers removed
- [ ] Every `FR` / `AC` and Point 9 regression check is covered by at least one sub-task
- [ ] Dependencies are ordered and acyclic

## Human Approval
- **Approved by:** `<HUMAN APPROVER>`
- **Date:** `<DATE>`

## Notes / Blockers
- `<none>`
