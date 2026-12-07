# GitHub Copilot Instructions

Read `AGENTS.md` as the **Single Source of Truth** for coding standards, code structure, build/test commands, do-not rules, and Hybrid SDD workflow rules.

## Workflow Summary
1. Run `sdd-foundation-gate` before feature work to ensure all foundation docs are present and current.
2. Run `sdd-specify` (Jira Story / Parent Ticket level): human provides Intake + authors **Points 1–5**; Copilot validates Points 1–5 without editing them, then analyzes the codebase to draft **Points 6–11** tagged `[AI-Suggested — Verify]`.
3. Wait for human verification, removal of `[AI-Suggested — Verify]`, decisions in Points 6a/6b/10/11, and explicit `Approved` status.
4. Run `sdd-task` (Jira Sub-task level): propose ordered `[AI-Suggested — Verify]` Jira Sub-tasks in `docs/tasks/<ticket-id>.md` (or validate a human-authored plan read-only).
5. Execute approved sub-tasks one at a time only after explicit human approval, verifying every Definition of Done item.

Never modify human-authored Points 1–5. Never invent Jira keys or self-approve. Never silently deviate from an approved spec or sub-task plan.
