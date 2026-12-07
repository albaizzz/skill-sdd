# SDD SKILL

Toolkit for **Hybrid Specification-Driven Development** across AI coding agents. **People own business requirements, scope, and key decisions (Points 1–5 + approvals); AI analyzes the codebase to draft technical impact (Points 6–11) and task breakdowns tagged `[AI-Suggested — Verify]`, then implements only approved tasks.**

## Alur kerja

```text
sdd-foundation-gate
  → Intake (/sdd-specify): user tentukan Parent Ticket ID, nama, tipe, prioritas
  → Human authors Points 1–5 (Business Req, Goals, Out of Scope, Constraints, DoD)
  → AI validates Points 1–5 (quality bar & ambiguity check, tanpa mengubah teks user)
  → AI analyzes codebase & drafts Points 6–11 bertanda [AI-Suggested — Verify]
  → Human verifies, memutuskan Poin 6a/6b/10/11, hapus tag, & approves spec
  → Hybrid Jira Sub-task breakdown (/sdd-task): AI boleh suggest docs/tasks/<ticket-id>.md [AI-Suggested — Verify]
  → Human reviews, edits, & approves sub-task plan
  → AI executes approved sub-tasks one at a time & verifies DoD
```

| Skill | Tanggung jawab |
|---|---|
| `sdd-foundation-gate` | Membuat repo menjadi **AI-friendly** sebelum kerja fitur: menjalankan *Codebase Discovery* dulu lalu memastikan/membuat `PRD.md`, `ARCHITECTURE.md`, `DESIGN_SYSTEM.md` *(opsional untuk non-UI)*, `README.md`, `AGENTS.md` (standar kode & struktur kode kanonik), serta pointer tipis `CLAUDE.md` & `.github/copilot-instructions.md`. |
| `sdd-specify` | Level **Jira Story / Parent Ticket** (`docs/specs/<ticket-id>.md`, belum memecah sub-task). Memandu user mengisi Intake + menulis sendiri **Poin 1–5**, lalu AI menganalisa codebase untuk menyusun draft **Poin 6–11** bertanda `[AI-Suggested — Verify]` lengkap dengan rubrik kualitas & pertanyaan keputusan (6a, 6b, 10, 11). |
| `sdd-task` | Level **Jira Sub-task** (`docs/tasks/<ticket-id>.md`). Setelah spec parent `Approved`, AI boleh memecah spec menjadi daftar Jira Sub-task (`ST1`, `ST2`, … dengan `Jira Sub-task Key` atau `TBD`, `Layer`, `Owner`, `DoD`) bertanda `[AI-Suggested — Verify]` atau memvalidasi plan tulisan manusia secara read-only. Eksekusi berjalan hanya setelah human approval. |

Spec dan task plan **tidak boleh berstatus `Approved`** selama masih ada penanda `[AI-Suggested — Verify]` yang belum diverifikasi manusia. Hanya manusia yang menyetujui spec dan task plan.

## Install

### GitHub CLI — pilih platform

Dengan versi GitHub CLI yang menyediakan `gh skill`, pasang skills ke repository aktif:

```bash
gh skill install albaizzz/sdd-skill --all --agent opencode
gh skill install albaizzz/sdd-skill --all --agent codex
gh skill install albaizzz/sdd-skill --all --agent github-copilot
gh skill install albaizzz/sdd-skill --all --agent claude-code
```

Jalankan perintah untuk platform yang digunakan. GitHub CLI memilih lokasi skill native platform tersebut.

### Plugin native

**GitHub Copilot CLI**

```bash
copilot plugin install albaizzz/sdd-skill
```

Untuk memuat plugin dari clone lokal:

```bash
copilot --plugin-dir /path/to/sdd-skill
```

**Claude Code**

```bash
claude plugin marketplace add albaizzz/sdd-skill
claude plugin install sdd@sdd-skill
```

### Install skills dan entry-point docs ke target repository

Tanpa clone:

```bash
curl -fsSL https://raw.githubusercontent.com/albaizzz/sdd-skill/main/install.sh | bash -s -- /path/to/your/repo
```

Dari clone:

```bash
./install-foundation.sh /path/to/your/repo
```

Installer menyalin skills ke `.agents/skills/` (Codex dan GitHub Copilot), `.opencode/skills/`, dan `.claude/skills/`, serta memasang `AGENTS.md`, `CLAUDE.md`, dan `.github/copilot-instructions.md`. Skill plugin juga tersedia dari direktori `skills/` pada repository ini. Jika file instruksi target sudah berisi aturan SDD, installer mempertahankannya; periksa dan gabungkan aturan baru bila instruksinya masih memakai alur lama.

## Mulai menggunakan

1. Jalankan `sdd-foundation-gate` untuk membuat repo AI-friendly (Codebase Discovery + verifikasi/pembuatan `PRD.md`, `ARCHITECTURE.md`, `DESIGN_SYSTEM.md` jika UI, `README.md`, `AGENTS.md`, `CLAUDE.md`, dan `.github/copilot-instructions.md`).
2. Jalankan `sdd-specify`. Isi **Intake** (Ticket ID pilihan Anda, nama fitur, tipe `feature|bugfix|refactor|spike`, prioritas) lalu tulis sendiri **Poin 1–5** (*Business Requirement, Goals, Out of Scope, Constraints, Definition of Done*).
3. Setelah Poin 1–5 lolos *quality bar* & cek ambiguitas, AI akan menganalisa codebase dan menyusun draft **Poin 6–11** bertanda `[AI-Suggested — Verify]` beserta pertanyaan keputusan untuk Poin **6a, 6b, 10, dan 11**.
4. Review seluruh saran AI di `docs/specs/<ticket-id>.md`, isi keputusan pada Poin 6a/6b/10/11, hapus penanda `[AI-Suggested — Verify]`, lalu ubah status ke `Approved`.
5. Jalankan `sdd-task` untuk menghasilkan usulan breakdown task di `docs/tasks/<ticket-id>.md` (bertanda `[AI-Suggested — Verify]`) — atau tulis sendiri lalu minta `sdd-task` memvalidasinya.
6. Review, edit bila perlu, hapus penanda `[AI-Suggested — Verify]`, lalu setujui task plan (`Approved`).
7. Minta AI mengerjakan task satu per satu dari task plan yang sudah disetujui dan memverifikasi DoD setiap task.

Contoh prompt:

```text
Gunakan sdd-foundation-gate untuk memeriksa konteks dan standar kode proyek ini.

Gunakan sdd-specify untuk membuat spec Jira Story baru. Parent Ticket ID saya ORD-100,
tipe feature, priority P1. Pandu saya mengisi Poin 1-5 dulu, lalu analisa
codebase untuk memberi saran Poin 6-11.

Spec docs/specs/ORD-100.md sudah saya review, semua [AI-Suggested — Verify]
sudah dihapus, dan statusnya Approved. Gunakan sdd-task untuk memecahnya menjadi
usulan Jira Sub-task di docs/tasks/ORD-100.md.

Sub-task plan docs/tasks/ORD-100.md sudah saya review dan Approved.
Jalankan ST1 dan verifikasi DoD-nya.
```

## Struktur repository

```text
skills/
├── sdd/
├── sdd-foundation-gate/
│   └── templates/
├── sdd-specify/
│   ├── references/quality-rubric.md
│   └── templates/SPEC.md
├── sdd-task/
│   └── templates/TASKS.md
├── foundation-gate/ (legacy alias)
└── spec-writer/ (legacy alias)

AGENTS.md
CLAUDE.md
.github/copilot-instructions.md
install.sh
install-foundation.sh
specs.md
```

`skills/` adalah sumber skill untuk plugin dan instalasi lintas platform. `AGENTS.md` menjadi entry point untuk Codex, OpenCode, dan GitHub Copilot; Claude Code menggunakan `CLAUDE.md`.
