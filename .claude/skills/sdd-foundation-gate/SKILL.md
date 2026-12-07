---
name: sdd-foundation-gate
description: >
  Makes a repository AI-friendly before any feature work begins. Runs Codebase Discovery first,
  then verifies or creates the AI-Friendly Foundation Suite (PRD.md, ARCHITECTURE.md,
  DESIGN_SYSTEM.md [optional for non-UI projects], README.md, AGENTS.md, CLAUDE.md, and
  .github/copilot-instructions.md) so AI agents follow real coding standards and code structure.
  Use when onboarding a repo to SDD, or when the user says "foundation", "gate", "constitution",
  "setup project", "ai-friendly", or "buat PRD/ARCHITECTURE/AGENTS".
---

# SKILL: sdd-foundation-gate

## Core Purpose
Turn any repository (greenfield or existing/brownfield) into an **AI-friendly project** before feature specification begins. By codifying product context, architecture, **code structure**, and **coding standards** in version-controlled foundation documents, every AI coding agent works consistently with the team's conventions.

This skill runs once per project (and again only when foundation docs are missing or stale). It does **not** write feature specifications (`sdd-specify`) or Jira Sub-task plans (`sdd-task`).

---

## AI-Friendly Foundation Suite

| File | Location | Purpose | Required? |
|---|---|---|---|
| `PRD.md` | `<root>/PRD.md` or `<root>/docs/PRD.md` | Product/business context: problem, target users, KPIs, non-goals, constraints | **Required** |
| `ARCHITECTURE.md` | `<root>/ARCHITECTURE.md` or `<root>/docs/ARCHITECTURE.md` | Technical structure: folder/module layout, request/data flow, services, DB, deployment | **Required** |
| `DESIGN_SYSTEM.md` | `<root>/DESIGN_SYSTEM.md` or `<root>/docs/DESIGN_SYSTEM.md` | UI/UX tokens, typography, spacing, components, accessibility, Figma references | **Required for UI projects** *(may state `N/A — no UI` for pure backend/CLI/library repos)* |
| `README.md` | `<root>/README.md` | Repository onboarding: overview, prerequisites, local setup, run/test commands, index of foundation docs | **Required** |
| `AGENTS.md` | `<root>/AGENTS.md` | **Canonical Coding SOP & SDD Rules** (Single Source of Truth): tech stack, code structure conventions, code style/lint/formatting, test/build commands, git workflow, do-not rules | **Required** |
| `CLAUDE.md` | `<root>/CLAUDE.md` | Thin Claude Code entry point pointing to `AGENTS.md` (avoids rule duplication) | **Required** |
| `.github/copilot-instructions.md` | `<root>/.github/copilot-instructions.md` | Thin GitHub Copilot entry point pointing to `AGENTS.md` (avoids rule duplication) | **Required** |

Templates live in `templates/` inside this skill folder.

---

## Step 1 — Foundation Audit (Always Run First)
Check the repository for all 7 files above and report a status table:

```text
PRD.md                             ✅ present (2.1 KB)
ARCHITECTURE.md                    ✅ present (3.4 KB)
DESIGN_SYSTEM.md                   ⚪ N/A — backend/CLI repo (or ❌ missing)
README.md                          ✅ present (1.8 KB)
AGENTS.md                          ❌ missing
CLAUDE.md                          ❌ missing
.github/copilot-instructions.md    ❌ missing
```

A file counts as **present** only if it has **substantive content** (not empty, not raw template placeholders `<...>`, and not conflicting with the codebase). For `CLAUDE.md` and `.github/copilot-instructions.md`, confirm they point to `AGENTS.md` and do not contradict it.

## Step 2 — Gate Decision
- **All required files substantive and consistent → PASS.** Report PASS and stop. Feature work may proceed to `/sdd-specify`.
- **Any required file missing, stubbed, or conflicting → BLOCK.** Say: *"Feature specification is blocked. Repository foundation docs are incomplete."* Proceed to Step 3.

---

## Step 3 — Codebase Discovery First (Existing / Brownfield Repos)
Before asking the developer technical questions that already live in code, perform **targeted read-only discovery** (protect context budget; do not scan build/vendor folders):
1. **Manifests & runtimes:** `package.json`, `pnpm-workspace.yaml`, `go.mod`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `pom.xml`, `build.gradle`, `Dockerfile`, `Makefile`.
2. **Code structure:** top-level directory tree (`maxdepth 2–3`) and entry points (`src/`, `cmd/`, `internal/`, `app/`, `tests/`).
3. **Coding standards & tooling:** `.eslintrc*`, `eslint.config.*`, `.prettierrc*`, `tsconfig.json`, `ruff.toml`, `.golangci.yml`, `.editorconfig`, `biome.json`.
4. **CI & Git conventions:** `.github/workflows/*`, `.gitlab-ci.yml`, recent commit style (`git log -n 10 --oneline`).
5. **UI presence check:** detect whether the repo has frontend/UI frameworks (React, Next.js, Vue, Flutter, Tailwind, etc.) to determine if `DESIGN_SYSTEM.md` applies or is `N/A — no UI`.

Cite `file:line` for every discovered fact. Mark anything inferred or unverified as `assumed — verify`.

---

## Step 4 — Create or Update Missing Foundation Docs (One File at a Time)
Process missing/incomplete files in this order:
`PRD.md → ARCHITECTURE.md → DESIGN_SYSTEM.md (if UI) → AGENTS.md → README.md → CLAUDE.md → .github/copilot-instructions.md`

### Authoring Modes
- **Business-owned (`PRD.md`):** Interview the developer/product owner (max **3 rounds**). Fill gaps with `assumed — verify` instead of blocking indefinitely.
- **Codebase-derived (`ARCHITECTURE.md`, `AGENTS.md`, `README.md`, and `DESIGN_SYSTEM.md` if UI tokens exist in code):**
  - Pre-fill discovered facts from Step 3 (tech stack, folder/module structure, lint/format/test/build commands, CI workflow) clearly tagged **`[AI-Suggested — Verify]`** where confirmation is needed.
  - Ask **only targeted follow-up questions** (max **2–3 rounds** per file) for conventions not visible in code (e.g., forbidden patterns/do-not rules, branch/PR workflow, deployment target, Figma URL).
- **Thin Agent Entry Points (`CLAUDE.md`, `.github/copilot-instructions.md`):**
  - Generate from `templates/CLAUDE.md` and `templates/copilot-instructions.md` so they point cleanly to `AGENTS.md` as the **Single Source of Truth**. Never duplicate the full Coding SOP across multiple files.

### Verification Before PASS
1. Ask the developer to review any `[AI-Suggested — Verify]` or `assumed — verify` items in the created docs.
2. Re-run **Step 1**. When all required files have substantive, verified content (and `AGENTS.md` keeps the Hybrid SDD Rules section), report **PASS** and hand off to `/sdd-specify`.

---

## Question Sets (Only Ask What Codebase Discovery Didn't Answer)

**PRD.md** (product & business context)
- What does this product/service do in one sentence, and who are its target users?
- What top 3–5 functional areas or problems does it solve?
- Key business goals / KPIs, non-goals, and regulatory/timeline constraints?
- Greenfield or evolving an existing system?

**ARCHITECTURE.md** (structure & data flow)
- Monolith or microservices? High-level request/data flow?
- Key services/modules and how they communicate (REST, gRPC, events/queues)?
- Database, migration policy, external dependencies, and deployment target?

**DESIGN_SYSTEM.md** (UI projects only; skip with `N/A — no UI` for pure backend/CLI/libraries)
- Platform, UI framework, brand/semantic color tokens, typography, spacing/radius?
- Core component library, dark mode / accessibility standards, and Figma reference?

**AGENTS.md** (canonical Coding SOP & structure code)
- Naming & module placement conventions (where new routes/services/components/tests must live)?
- Mandatory code style, error-handling, typing, and lint/format/test commands?
- Git workflow (branch naming, commit format, PR checks)?
- **Do-not rules** (forbidden libraries/patterns, secrets handling, migration safety)?

**README.md** (developer & AI quick onboarding)
- Prerequisites, environment setup (`.env.example`), local run/test commands, and links to `PRD.md`, `ARCHITECTURE.md`, `AGENTS.md`?

---

## Hard Rules
- **Never skip the gate** when starting feature work.
- **Never write empty placeholder stubs** to fake a PASS — every required document must contain substantive project-specific content.
- **Keep `AGENTS.md` as the Single Source of Truth** for Coding SOP & SDD rules; `CLAUDE.md` and `.github/copilot-instructions.md` must remain thin pointers to `AGENTS.md`.
- **Never silently overwrite** existing substantive docs; if an existing doc conflicts with the codebase, flag the conflict with `file:line` and ask the developer before updating.
- **Never write feature specifications or Jira Sub-task plans here** — hand off to `/sdd-specify` once the gate reports PASS.

## Reference
- Templates: `templates/` (`PRD.md`, `ARCHITECTURE.md`, `DESIGN_SYSTEM.md`, `README.md`, `AGENTS.md`, `CLAUDE.md`, `copilot-instructions.md`)
- Next phase (Jira Story / Parent Ticket spec): `sdd-specify`
- Jira Sub-task breakdown & execution: `sdd-task`
