# AGENTS.md — Repository Instructions (SDD)

Read this first. It governs every AI agent (opencode, Claude Code, Codex, GitHub Copilot) working in this repo.

## Specification-Driven Development (MANDATORY)

This project follows **Hybrid SDD: no code touches the codebase until a 13-point technical specification and task plan are verified and approved by a human.**

### Lifecycle
```text
Foundation Gate → Intake (User Ticket ID) → Human-Authored Core (Points 1–5)
→ AI Codebase Analysis & Draft (Points 6–11 [AI-Suggested — Verify])
→ Human Verification & Approval → Hybrid Task Breakdown (/sdd-task [AI-Suggested — Verify])
→ Human Task Approval → AI Implementation → Verification → Done
```

1. **Foundation Gate (`sdd-foundation-gate`)** — makes the repo AI-friendly before feature work: `PRD.md`, `ARCHITECTURE.md`, `DESIGN_SYSTEM.md` *(optional `N/A — no UI` for backend/CLI)*, `README.md`, `AGENTS.md` (canonical Coding SOP), plus thin pointers `CLAUDE.md` and `.github/copilot-instructions.md` must exist with substantive content. Missing → run Codebase Discovery first, then interview the developer (≤3 rounds per file) and mark unknowns `assumed — verify`.
2. **Intake & Human-Authored Core (Points 1–5)** — at the **Jira Story / Parent Ticket** level, the user defines `Parent Ticket ID`, story name, type (`feature | bugfix | refactor | spike`), priority, and authors Points **1–5** (`Business Requirement`, `Goals`, `Out of Scope`, `Constraints`, `Definition of Done`) in `docs/specs/<ticket-id>.md`. AI guides, validates quality/ambiguity, and **never writes or modifies Points 1–5** (and does not break down sub-tasks here).
3. **AI Codebase Analysis & Technical Draft (Points 6–11)** — after Points 1–5 pass quality checks, AI performs targeted codebase reads and drafts Points **6, 6a, 6b, 7, 8, 9, 10, 11** tagged `[AI-Suggested — Verify]`, with explicit decision prompts for Points **6a, 6b, 10, and 11**.
4. **Human Verification & Approval** — AI grades all 13 points and reports gaps/risks. A spec **cannot be Approved** while any `[AI-Suggested — Verify]` tag or open human decision in 6a/6b/10/11 remains. Only a human approves the spec; AI never self-approves.
5. **Hybrid Jira Sub-task Breakdown (`/sdd-task`)** — after parent spec approval, AI may propose an ordered **Jira Sub-task** plan (`ST1`, `ST2`, … with `Jira Sub-task Key` supplied by user or `TBD`) in `docs/tasks/<ticket-id>.md` tagged `[AI-Suggested — Verify]` (or validate a human-authored sub-task plan read-only).
6. **Sub-task Approval** — a human reviews, edits if needed, removes `[AI-Suggested — Verify]`, and approves `docs/tasks/<ticket-id>.md` before implementation.
7. **Implementation** — AI executes approved sub-tasks one at a time in dependency order. No silent deviation.
8. **Verification** — run spec DoD + tests; report pass/fail per item. Never declare Done with failures.

The 13 specification points are:
   1 Business Requirement, 2 Goals, 3 Out of Scope, 4 Constraints, 5 Definition of Done, 6 Technical Solution, 6a Security & Compliance, 6b Decision Record, 7 Database Impact Changes, 8 Code Impact (with `file:line` and callers), 9 Testing & Regression, 10 Backward Compatibility & Rollback, 11 Deployment & Migration.

### Hard Rules
- Human owns Intake + Points 1–5. AI must never invent Ticket IDs or write/edit human-authored Points 1–5.
- Every AI-drafted section in Points 6–11 or in `docs/tasks/<ticket-id>.md` MUST be tagged `[AI-Suggested — Verify]`. Never remove that tag without explicit human confirmation.
- Never implement without a human-approved spec and task plan. Never self-approve.
- Every codebase claim cites `file:line`. Unverified → `assumed — verify`. Never invent symbols or filenames.
- Spec lifecycle: `Draft → In Review → Approved → Task Breakdown → In Implementation → Deployed → Done`.

## Reference
- Foundation workflow: `skills/sdd-foundation-gate/SKILL.md` (legacy alias: `skills/foundation-gate/SKILL.md`).
- Workflow router: `skills/sdd/SKILL.md`.
- Hybrid 13-point spec workflow: `skills/sdd-specify/SKILL.md` (and `skills/sdd-specify/references/quality-rubric.md`).
- Hybrid task workflow: `skills/sdd-task/SKILL.md`.
- Process detail + one-shot example: `specs.md`.
- Templates: `skills/sdd-foundation-gate/templates/`, `skills/sdd-specify/templates/`, and `skills/sdd-task/templates/`.

## Coding SOP
- Tech stack & versions: Markdown skills/templates, Bash installers, JSON manifests; no application framework or package manager.
- Project structure: `skills/<name>/` is the canonical plugin skill tree; `.agents/skills/`, `.claude/skills/`, and `.opencode/skills/` are native install targets.
- Code style: Follow the existing Markdown structure and skill frontmatter. Bash scripts use `set -euo pipefail` and quote variable expansions.
- Build/lint/typecheck: Not configured.
- Validation: `bash -n install.sh install-foundation.sh`; inspect Markdown and plugin manifests for structural consistency.
- Git workflow: Branch naming and commit format are `assumed — verify`; human review/approval is required before merging workflow changes.
- Do-not rules: No secrets in source; no feature implementation before both spec and task-plan approval; do not modify human-authored Points 1–5 or silently drop `[AI-Suggested — Verify]` tags.
