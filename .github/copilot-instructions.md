# GitHub Copilot Instructions

Read `AGENTS.md` and follow the Hybrid SDD workflow:

1. Run `sdd-foundation-gate` before feature work.
2. Run `sdd-specify` (Jira Story / Parent Ticket level): the developer or product owner provides Intake (Parent Ticket ID, story name, type, priority) and authors **Points 1–5**. AI validates Points 1–5 without editing them, then analyzes the codebase and drafts **Points 6–11** tagged `[AI-Suggested — Verify]` with human decision prompts for Points 6a, 6b, 10, and 11.
3. A human verifies all suggestions, removes `[AI-Suggested — Verify]`, finalizes decisions, and approves the parent spec.
4. Run `sdd-task` (Jira Sub-task level): AI may propose ordered `[AI-Suggested — Verify]` Jira Sub-tasks (`ST1`, `ST2`, … with `Jira Sub-task Key` or `TBD`) in `docs/tasks/<ticket-id>.md` (or validate a human-authored plan read-only).
5. A human reviews, removes `[AI-Suggested — Verify]`, and approves the sub-task plan before Copilot executes approved sub-tasks one at a time.

Never modify human-authored Points 1–5. Never self-approve or silently deviate from an approved plan. Verify every task against its Definition of Done.

Copilot skills are available from the `skills/` plugin directory or `.agents/skills/`. See `README.md` for installation and usage.
