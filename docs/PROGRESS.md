# Progress

Last updated: 20 Dec 2026 (by Claude). Demo target: 21 Dec 2026.

## Current task
**`docs/tasks/00-phase-0-scaffold.md`** — branch `phase-0-scaffold` (cut from `setup/initial`).

Founder tells Codex: "Read AGENTS.md and do the current task."

## Phases (P0 = must work for the demo, P1 = next, P2 = deferred)
| # | Phase | Priority | Status | Task file |
|---|-------|----------|--------|-----------|
| 0 | App scaffold, test harness, env example | P0 | READY (waiting for Codex) | `tasks/00-phase-0-scaffold.md` |
| 1 | Supabase schema, migrations, RLS, auth, role dashboards | P0 | NOT STARTED | not written yet |
| 2 | SmartMart seeded dataset, catalog, sessions, spreadsheet, charts | P0 | NOT STARTED | not written yet |
| 3 | OpenAI assistant, scoped tools, proposal/preview/approval, event log | P0 | NOT STARTED | not written yet |
| 4 | Report editor, submission, grounded viva, rubric, Talent Evidence Profile | P0 | NOT STARTED | not written yet |
| 5 | Employer discovery, shortlist/invite, student statuses (briefs = P1) | P0/P1 | NOT STARTED | not written yet |
| 6 | College and admin dashboards, labeled demo evidence, seed/reset | P1 | NOT STARTED | not written yet |
| 7 | Railway deploy, security review, e2e QA, demo script, screenshots | P0 | NOT STARTED | not written yet |

If time runs short: cut P2 and P1 polish first, never the P0 end-to-end path (PRD section 13).

## Critical-path demo checklist (all UNVERIFIED until proven)
Student signs up -> starts SmartMart -> spreadsheet + charts + AI chat + report -> AI proposal approved/rejected -> submit -> viva -> evidence report -> employer signs up, discovers student, shortlists/invites -> student sees invite -> college sees affiliated student -> admin sees counters -> live Railway URL.

## Acceptance table (PASS / FAIL / UNVERIFIED only)
| Task | Criterion | Status | Evidence |
|------|-----------|--------|----------|
| 00 | All criteria in task file | UNVERIFIED | not run yet |

## Founder actions pending
- Before Phase 1: create a NEW Supabase project and a NEW Railway service (see `docs/DEPLOYMENT.md`). Keys go into your local `.env` and Railway variables only, never into chat or Git.
