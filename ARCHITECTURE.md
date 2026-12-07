# Architecture

> Project: `SDD SKILL`
> Type: `Static, multi-agent skills toolkit`
> Languages/Frameworks: `Markdown skills and templates, Bash installers, JSON plugin manifests; no fixed frontend framework`

## 1. System Overview

SDD SKILL is distributed as instructions and skills that run inside supported AI coding agents. It has no application backend or database of its own. Feature specifications and task plans are Markdown files stored in the user's target repository; any database schema or DDL discussed in a feature spec belongs to that target application.

```text
SDD SKILL GitHub repository
        │ installer / plugin
        ▼
Target repository + AI coding agent
        │
        ├── sdd-foundation-gate: Codebase Discovery + AI-Friendly Foundation Suite
        │                        (PRD, ARCHITECTURE, DESIGN_SYSTEM, README, AGENTS, CLAUDE, copilot-instructions)
        ├── sdd-specify: Jira Story/Parent Ticket — human supplies Intake + authors Points 1–5;
        │                AI analyzes codebase & drafts Points 6–11 [AI-Suggested — Verify]; human decides 6a/6b/10/11 & approves
        ├── sdd-task: Jira Sub-task plan — AI proposes ordered sub-tasks [AI-Suggested — Verify] from approved spec
        │             (or validates human-authored plan); human verifies & approves
        └── AI executes approved sub-tasks one at a time in the target repository and verifies DoD

Optional for frontend work:
Target repository Figma design ── Figma MCP ── AI coding agent
```

## 2. Folder / Module Structure

```text
.
├── skills/
│   ├── sdd/                   # Workflow router
│   ├── sdd-foundation-gate/   # AI-Friendly Foundation Suite & Codebase Discovery gate
│   │   └── templates/         # PRD, ARCHITECTURE, DESIGN_SYSTEM, README, AGENTS, CLAUDE, copilot-instructions
│   ├── sdd-specify/           # Hybrid 13-point spec (Jira Story/Parent Ticket)
│   │   ├── references/        # Quality rubric, Good vs. Bad examples, spec-type guide
│   │   └── templates/         # 13-point SPEC.md template
│   ├── sdd-task/              # Hybrid Jira Sub-task breakdown & validation
│   ├── foundation-gate/       # Legacy alias for sdd-foundation-gate
│   └── spec-writer/           # Legacy alias for sdd-specify
├── .agents/skills/            # Codex and GitHub Copilot skill path
├── .claude/skills/            # Claude Code skills
├── .opencode/skills/          # OpenCode skills
├── .claude-plugin/            # Claude plugin and marketplace manifests
├── .github/                   # GitHub Copilot instructions
├── install.sh                # Downloads a GitHub archive and invokes the installer
├── install-foundation.sh     # Copies skills and entry-point instructions to a target repo
├── specs.md                  # SDD workflow reference
├── PRD.md
├── DESIGN_SYSTEM.md
└── ARCHITECTURE.md
```

`sdd-task` is packaged at `skills/sdd-task/SKILL.md` with its task-plan template under `skills/sdd-task/templates/`.

## 3. Request Lifecycle (Data Flow)

1. A developer installs the skills into a target repository or loads the plugin in a supported AI agent.
2. `sdd-foundation-gate` runs Codebase Discovery and verifies or creates the AI-Friendly Foundation Suite (`PRD.md`, `ARCHITECTURE.md`, `DESIGN_SYSTEM.md` [if UI], `README.md`, `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`) before feature work.
3. A developer or product owner runs `sdd-specify`, provides Intake (Ticket ID, name, type, priority), and authors **Points 1–5**. AI validates Points 1–5 without editing them, then analyzes the codebase and drafts **Points 6–11** tagged `[AI-Suggested — Verify]` with human decision prompts for Points 6a, 6b, 10, and 11.
4. A human verifies all suggestions, removes `[AI-Suggested — Verify]`, finalizes decisions, and approves the specification.
5. `sdd-task` proposes an ordered `[AI-Suggested — Verify]` task plan in `docs/tasks/<ticket-id>.md` from the approved spec (or validates a human-authored plan read-only).
6. A human reviews, removes `[AI-Suggested — Verify]`, and approves the task plan. The AI executes approved tasks one at a time in dependency order and verifies each task against its Definition of Done.
7. For frontend work, the agent may read the target project's Figma design through Figma MCP.

## 4. Components & Communication

| Component | Responsibility | Communication | Consumers |
|---|---|---|---|
| Skills and templates | Guide the SDD phases and define document structure | Markdown instructions consumed by the agent runtime | Developers, product owners, AI agents |
| Platform entry points | Load or reference the correct skill for each agent | Local Markdown configuration | Supported AI coding agents |
| Installers | Download and copy skills and instructions into a target repository | Shell commands; GitHub archive over HTTPS | Project maintainers |
| Figma MCP | Expose target-project design references for frontend work | MCP connection provided by the user's environment | AI coding agent |
| Target repository | Stores foundation docs, human-authored specs, task plans, and implementation | Version-controlled files | Human contributors and AI agents |

`sdd-task` is distributed from `skills/sdd-task/` alongside the other canonical skills.

## 5. Data Layer

- SDD SKILL has no application database.
- Foundation documents, feature specifications, task plans, and implementation changes live in the target repository.
- Database changes for a target feature are described in that feature's 13-point specification, including DDL and migration considerations when applicable.
- The target project's own database type, schema conventions, and migration process must be discovered from its foundation documents and codebase; SDD SKILL imposes none.

## 6. External Dependencies

- GitHub hosts the source repository and downloadable installer archive.
- Supported AI agent runtimes load the skills and execute approved tasks.
- Figma MCP is optional and is used when the target frontend project has Figma designs.
- No SDD SKILL backend, database, queue, cache, or third-party application API is required.

## 7. Observability

- Workflow state is represented in the spec and task documents and their lifecycle statuses.
- Process metrics may be tracked per ticket: time to spec, review rounds, rework rate, and defects attributable to specification gaps.
- Metrics are not automatically collected by a service; automated collection is `assumed — verify`.

## 8. Deployment

- Skills are distributed from the GitHub repository through platform plugin mechanisms and shell installers.
- The installer downloads the selected GitHub ref and copies skills and entry-point instructions into a target repository.
- There is no SDD SKILL service to deploy. Feature implementations are deployed by the target project's own release process.

## 9. Key Decisions

- Human authorship is strictly preserved for Intake (Ticket ID) and Points 1–5 (business requirements, goals, scope boundaries, constraints, and acceptance criteria).
- AI accelerates technical analysis by drafting Points 6–11 and task breakdowns from codebase reads, always tagged `[AI-Suggested — Verify]` until verified by a human.
- Decisions in Points 6a, 6b, 10, and 11 plus final approval of both spec and task plan belong exclusively to humans.
- SDD SKILL stays framework- and database-agnostic; target-project architecture governs implementation details.
