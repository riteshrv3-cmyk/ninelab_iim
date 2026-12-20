# NineLab MVP — Agent rules (read this first)

Date started: 20 Dec 2026. Demo target: 21 Dec 2026. Repo is PUBLIC: never write a secret anywhere.

## Who does what
- **Claude = manager.** Plans, writes task files in `docs/tasks/`, reviews your diff and report, updates `docs/PROGRESS.md` and `docs/DECISIONS.md`. Does not write app code.
- **Codex = implementer.** Writes and fixes code, runs checks, reports truthfully.
- **Founder (Ritesh)** gives approvals, keys, service access. He only tells you: "Read AGENTS.md and do the current task."

## Codex loop (do this every time)
1. Read this file, `docs/PRD.md`, `docs/PROGRESS.md`.
2. Open the file named under **Current task** in `docs/PROGRESS.md` (`docs/tasks/NN-*.md`). Do only that task.
3. Run `git rev-parse --show-toplevel`: it must be this folder (not the home folder). Stop if not. Work on the branch the task names. Never commit to `main`.
4. Implement. Run the checks the task lists. Fix failures.
5. Write the report to `docs/reports/NN-*.md` using the template at the end of the task file. Update the acceptance table in `docs/PROGRESS.md` (PASS / FAIL / UNVERIFIED only) and the PLANNED/IMPLEMENTED marks in `docs/ARCHITECTURE.md`.
6. Commit on the task branch, `git push -u origin <branch>`, then STOP. Do not start the next task. Claude reviews the report and the diff.

## Project
Colleges bring students -> students do AI-assisted projects (flagship: SmartMart Retail Sales & Inventory Analysis, synthetic data) -> observable work becomes Talent Evidence Profiles -> employers discover and invite. Roles: Student, Employer, College, Admin. Full spec: `docs/PRD.md` (source of truth; do not edit it).
Stack: Next.js (App Router) + TypeScript + Tailwind, Supabase (Auth/Postgres/RLS), OpenAI via server routes only, Railway. Simple monolith. npm only.

## Commands (valid after Phase 0)
`npm run dev` | `lint` | `typecheck` | `test` | `build` | `test:e2e` | `check` (lint + typecheck + test + build).

## Non-negotiable rules
- Secrets only in environment variables (`.env.example` lists names). Never in code, docs, logs, commits.
- RLS plus server-side authorization. Public sign-up must never create an admin.
- Never run AI-generated code or SQL. AI proposes -> diff preview -> explicit student approval -> validated server action -> audit event.
- OpenAI key stays server-side only.
- Synthetic data is always labeled DEMO. No invented traction, employers, hires or skill claims.
- Never touch `ninelab.in` or any existing ninelab Supabase/Railway project.
- Simple, tested code over ambitious mockups. Do not add libraries or features outside the task.
- Never fabricate logs, URLs or results. Not run = UNVERIFIED.

## Definition of done
`npm run check` passes, report written, `docs/PROGRESS.md` updated, branch pushed, truthful list of what was NOT checked.
