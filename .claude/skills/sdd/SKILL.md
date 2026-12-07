---
name: sdd
description: >
  Routes Hybrid SDD work through sdd-foundation-gate, sdd-specify, and sdd-task.
  Use when a request spans multiple phases of the SDD workflow.
---

# SDD Workflow Router

Use the phase-specific skill; do not bypass human verification or approval gates.

1. If project AI-friendly foundation documents (`PRD.md`, `ARCHITECTURE.md`, `DESIGN_SYSTEM.md` [if UI], `README.md`, `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`) are missing or stale, use `sdd-foundation-gate`.
2. For a **Jira Story / Parent Ticket** specification (`docs/specs/<ticket-id>.md`), use `sdd-specify`:
   - Human supplies Intake (Parent Ticket ID, story name, type, priority) and authors **Points 1–5** (AI never writes or edits Points 1–5). `sdd-specify` does not break down sub-tasks.
   - Once Points 1–5 pass quality checks, AI analyzes the codebase and drafts **Points 6–11** tagged `[AI-Suggested — Verify]` with decision prompts for Points 6a, 6b, 10, and 11.
   - Human verifies all suggestions, removes `[AI-Suggested — Verify]`, decides 6a/6b/10/11, and approves the spec.
3. After human approval of the spec, use `sdd-task` to break the parent spec into ordered **Jira Sub-tasks** (`ST1`, `ST2`, … with `Jira Sub-task Key` or `TBD`) in `docs/tasks/<ticket-id>.md` tagged `[AI-Suggested — Verify]` (or validate a human-authored sub-task plan read-only).
4. Execute one sub-task at a time only after the human verifies and explicitly approves the sub-task plan and asks for implementation.

Never modify human-authored Points 1–5. Never remove `[AI-Suggested — Verify]` without explicit human confirmation. Never self-approve.
