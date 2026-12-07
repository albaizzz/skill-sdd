# AGENTS.md — Coding SOP

> Project: `<PROJECT_NAME>`
> These rules apply to every AI agent (opencode, Claude Code, Codex, GitHub Copilot) and human contributor working on this repo.

## SDD Rules (MANDATORY)
This project follows **Hybrid Specification-Driven Development**: no code touches the codebase until a 13-point technical spec and task plan are verified and approved by a human.

- Lifecycle: `sdd-foundation-gate → Intake → Human-Authored Core (Points 1–5) → AI Codebase Analysis (Points 6–11 [AI-Suggested — Verify]) → Human Approval → Hybrid Jira Sub-task Breakdown (/sdd-task) → Human Approval → Implementation → Verification → Done`.
- Foundation docs (`PRD.md`, `ARCHITECTURE.md`, `DESIGN_SYSTEM.md` [if UI], `README.md`, `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`) must exist with substantive content before feature work; missing ones are created via `sdd-foundation-gate` (Codebase Discovery first + targeted interview).
- Spec: `docs/specs/<ticket-id>.md` (13 points at the **Jira Story / Parent Ticket** level, see `specs.md`). Human owns Intake + Points 1–5; AI may draft Points 6–11 tagged `[AI-Suggested — Verify]` after codebase analysis. Human verifies, decides 6a/6b/10/11, removes tags, and approves; agents never self-approve.
- Sub-tasks: `docs/tasks/<ticket-id>.md` — AI may propose ordered **Jira Sub-tasks** (`ST1`, `ST2`, … with `Jira Sub-task Key` or `TBD`) tagged `[AI-Suggested — Verify]` from the approved spec; human reviews and approves before coding.
- Cite `file:line` for codebase claims; unverified → `assumed — verify`. Never invent symbols.
- No silent deviation from the approved spec.

## 1. Tech Stack & Versions
- Language: `<language>` `<version>`
- Framework: `<framework>` `<version>`
- Package manager: `<npm | pnpm | uv | go mod | ...>`

## 2. Project Structure Conventions
- `<folder layout — where what lives>`
- Naming: `<file/component/type naming rules>`

## 3. Code Style
- Lint: `<command>` (e.g. `npm run lint`)
- Formatting: `<formatter>`, config file: `<path>`
- Types: strict mode? explicit types required?
- Error handling: `<pattern, e.g. never swallow errors>`
- No comments unless asked? JSX/DSL conventions?

## 4. Testing
- Unit test command: `<command>`
- E2e/integration command: `<command>`
- Naming: `<test file naming>`
- Coverage requirement: `<threshold or none>`

## 5. Commands
- `dev`: `<command>`
- `build`: `<command>`
- `test`: `<command>`
- `lint`: `<command>`
- `typecheck`: `<command>`

## 6. Git Workflow
- Branch naming: `<e.g. feature/xxx>`
- Commit style: `<conventional commits? subject limit?>`
- PR conventions: `<template, reviewer required?>`

## 7. Do-Not Rules
- Forbidden patterns: `<e.g. no any, no lodash, no raw SQL in services>`
- Never commit: `.env`, secrets, credentials
- No force-push, no skipping tests/lint before merge
- `<other absolute rules>`

## 8. Environment & Secrets
- How env vars are loaded; where documented
- Secrets via `<vault | env | ...>` — never hardcoded
