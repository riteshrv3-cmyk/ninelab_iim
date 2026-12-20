# Task 00 — Phase 0: app scaffold and test harness

Written by Claude (manager), 20 Dec 2026. For Codex. Read `AGENTS.md` and `docs/PRD.md` first.
Branch: create `phase-0-scaffold` from `setup/initial`. Never commit to `main`.
Repo folder: this folder (check `git rev-parse --show-toplevel`). Public repo: no secrets.

## Mission
Create the Next.js app skeleton and test harness. No product features. The shared docs already exist (written by Claude); do not rewrite them. Only update what is listed in "Docs to update".

## Scope
**A. Scaffold.** npm. Latest stable Next.js, App Router, TypeScript strict, Tailwind CSS, ESLint, `src/` dir, import alias `@/*`.
`create-next-app` refuses non-empty folders: scaffold into a temporary `_scaffold/` subfolder inside the repo, move its files up (do not overwrite `AGENTS.md`, `CLAUDE.md`, `docs/`, `.gitignore`), delete `_scaffold/`. Merge Next.js entries into the existing `.gitignore` (`.next`, `node_modules`, `.env*` but keep `.env.example`, `coverage`, `test-results`, `playwright-report`).

**B. Routes.**
- `/` : title "NineLab MVP" and one line "Demo build. All data is synthetic (DEMO)." Nothing else. No fake traction or employers.
- `GET /api/health` : `{ "status": "ok", "app": "ninelab-mvp", "time": "<ISO>" }`. No secrets, no env values.

**C. package.json scripts.** `dev`, `build`, `start` (plain `next start`), `lint`, `typecheck` (`tsc --noEmit`), `test` (Vitest, run once), `test:e2e` (Playwright), `check` = lint, typecheck, test, build in that order, stop on first failure.

**D. Tests.** Vitest: one unit test for the health route handler. Playwright: config with `webServer`, one smoke test (open `/`, expect "Demo build"; `/api/health` returns status ok). Install Chromium only (`npx playwright install chromium`). If the download fails, do not block: keep the config, mark e2e UNVERIFIED with the exact error.

**E. `.env.example`.** Names only, empty values, one comment line each, matching the table in `docs/DEPLOYMENT.md`. Never create a real `.env`.

## Docs to update (only these)
- `docs/DECISIONS.md`: add D-005 with exact installed versions (node, next, react, tailwindcss, typescript, vitest, playwright).
- `docs/ARCHITECTURE.md`: mark `src/app/` and `src/app/api/health/` and `tests/` IMPLEMENTED if true.
- `docs/PROGRESS.md`: set Phase 0 status, fill the acceptance table rows from your real results. Do not change the Current task line.
- `docs/TEST_PLAN.md`: nothing in Phase 0.

## Out of scope (do NOT do)
Supabase code or SQL, auth, roles, OpenAI calls, SmartMart data, spreadsheet, charts, deployment, Railway/Supabase CLI commands, UI beyond the home page, libraries other than Next/React/Tailwind/ESLint/TypeScript/Vitest/Playwright. Do not start Phase 1.

## Acceptance criteria
1. Work on branch `phase-0-scaffold`; toplevel is this folder; `main` untouched.
2. `npm install` succeeds; `package-lock.json` committed.
3. `npm run lint`, `typecheck`, `test`, `build` all pass.
4. `npm run check` passes end to end.
5. `npm run dev`: `/` shows "Demo build"; `/api/health` returns status ok (show curl output). Stop the server after.
6. `npm run test:e2e` passes, or UNVERIFIED with the exact error.
7. `.env.example` has names only; no `.env` tracked; `git grep -nE "sk-[A-Za-z0-9_-]{20,}|eyJ[A-Za-z0-9_-]{20,}"` finds nothing.
8. `npm run build` needs no env vars.
9. Pushed: `git push -u origin phase-0-scaffold`. If push fails, say so and give the exact command. Do not try other credentials.

If the sandbox has no network and `npm install` fails, STOP and report the exact command the founder must run.

## Commit
One or two commits on `phase-0-scaffold`, e.g. `chore: scaffold Next.js app and test harness (phase 0)`. Do not amend or force-push.

## Report template (write to `docs/reports/00-phase-0-scaffold.md`, then stop)
```
# Report 00 — Phase 0
Branch / commit(s):
Push result:
Summary (max 6 lines):
Acceptance table: # | PASS/FAIL/UNVERIFIED | evidence (last lines of command output)
Files changed:
Commands run:
Blockers:
NOT checked:
Founder action (one item only):
Phase 1 ready: yes/no
```
