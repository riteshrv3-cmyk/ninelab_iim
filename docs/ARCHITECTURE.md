# Architecture

Status words: **PLANNED** (not built) or **IMPLEMENTED** (built and checked). Codex updates these marks after each task. Source: `docs/PRD.md` section 8.

## Shape
Simple monolith: one Next.js (App Router, TypeScript, Tailwind) app. Server routes call Supabase and OpenAI. Browser never sees `SUPABASE_SERVICE_ROLE_KEY` or `OPENAI_API_KEY`. Deploy: one Railway web service, new Supabase project. No dependency on ninelab.in.

## Planned folders
| Path | Purpose | Status |
|------|---------|--------|
| `src/app/` | pages and route handlers | PLANNED (home page only after Phase 0) |
| `src/app/api/health/` | health check | PLANNED |
| `src/lib/` | Supabase clients, auth/role helpers, AI tool validators | PLANNED |
| `src/components/` | UI components | PLANNED |
| `supabase/migrations/` | SQL migrations and RLS | PLANNED |
| `tests/` | Vitest unit tests, Playwright e2e | PLANNED |
| `docs/tasks/`, `docs/reports/` | manager -> implementer task files, implementer -> manager reports | IMPLEMENTED |

## Roles
Student, Employer, College (self-register); Admin (pre-provisioned, never via public sign-up). Role is stored server-side in `profiles`; the client never chooses its own role. Status: PLANNED.

## Minimum tables (names only, all PLANNED)
profiles, colleges, college_invites, projects, project_datasets, project_sessions, worksheet_changes, ai_interactions, charts, report_versions, submissions, viva_questions, viva_answers, evaluations, employer_briefs, shortlists, invitations, activity_events.

## AI action flow (PLANNED, Phase 3)
Student prompt -> server builds scoped context from real project data -> model returns a structured proposal -> UI shows diff preview -> student approves or rejects -> validated server action applies it -> `activity_events` row written. No model-generated code or SQL is ever executed.

## Data labeling
SmartMart data and seeded demo records carry a visible DEMO / synthetic flag; real registrations are distinguishable. PLANNED.
