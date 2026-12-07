# `<PROJECT_NAME>`

One-paragraph overview of what this project does and who it is for.

## Prerequisites
- `<runtime / language version, e.g. Node.js 22 / Go 1.23 / Python 3.12>`
- `<database / local services, e.g. PostgreSQL 16, Redis>`

## Getting Started

```bash
# 1. Install dependencies
<install command>

# 2. Configure environment
cp .env.example .env

# 3. Run locally
<dev/start command>
```

## Common Commands

| Action | Command |
|---|---|
| Dev server | `<command>` |
| Build | `<command>` |
| Test (unit) | `<command>` |
| Test (integration/e2e) | `<command>` |
| Lint | `<command>` |
| Format / Typecheck | `<command>` |

## Project Structure

```text
<root>/
├── <src/ or cmd/>     # application source code
├── <tests/>           # automated tests
└── docs/
    ├── specs/         # 13-point feature specs (Jira Story / Parent Ticket)
    └── tasks/         # Jira Sub-task execution plans
```

## Foundation & AI Context Docs
- Product context: [PRD.md](./PRD.md)
- System architecture & module structure: [ARCHITECTURE.md](./ARCHITECTURE.md)
- UI/UX tokens & components: [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md) *(or N/A for non-UI projects)*
- Canonical Coding SOP & Hybrid SDD rules: [AGENTS.md](./AGENTS.md)
- Agent entry points: [CLAUDE.md](./CLAUDE.md), [.github/copilot-instructions.md](./.github/copilot-instructions.md)
