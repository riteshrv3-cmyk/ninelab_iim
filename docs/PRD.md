# NineLab MVP — Product Requirements Document

Version 1.0 | 20 December 2026 | Target demo: 21 December | SARTHI application: 22 December

> Source of truth. Converted from `NineLab_MVP_PRD.pdf` (v1.0, 20 Dec 2026). Do not edit without founder approval; record any deviation in `docs/DECISIONS.md`.

## 1. Product purpose and success criteria

NineLab is an AI-assisted practical-work and talent discovery marketplace. Colleges bring students; students learn by completing realistic projects with AI inside NineLab; NineLab records observable work and produces evidence-based profiles; employers discover talent and invite students to opportunities. Employment is the long-term outcome, not a promised result of this MVP.

MVP success means a judge can self-register, complete the flagship project, see AI-assisted changes and evidence evaluation, browse talent as an employer, view college progress and inspect admin activity. This must work end to end against a real database, not static screens. Synthetic records must be labeled DEMO. No invented traction, employers or hires.

## 2. Users and access

- **Student:** self-register with Supabase email/password, edit basic profile, optionally enter college invite code, do project, use AI, submit, answer viva, inspect Talent Evidence Profile and dashboard notifications.
- **Employer:** self-register, browse discoverable student talent profiles, filter by skills and project performance, open evidence reports, post a project brief, shortlist and invite, view candidate pipeline.
- **College:** self-register, see only affiliated students, their project progress, evidence status and employer invitations; read-only.
- **Admin:** restricted pre-provisioned admin account, manage demo records, inspect users/projects/submissions and pipeline, see evidence metrics. Public registration must never grant admin.

Role isolation: Supabase RLS and server-side authorization; no client-selected role can elevate privileges. Student data shown to employers must be an intentionally limited discoverable profile; never expose authentication credentials, private contact details or raw internal AI traces. For the demo, clearly explain that richer consent and privacy controls are later-phase work.

## 3. Demo journey

1. Judge opens separate Railway deployment URL; existing ninelab.in is untouched.
2. Judge signs up as Student with email/password, sets name and optional college code.
3. Student opens project catalog and starts SmartMart Retail Sales & Inventory Analysis.
4. Student works in embedded spreadsheet, charts, AI chat and report editor.
5. AI suggests analysis, spreadsheet changes, charts and report text. Student previews and approves each mutation before it is applied; rejection and revision are recorded.
6. Student submits work, answers 3–5 project-specific viva questions and receives an evidence-based report.
7. Employer logs in with a separately registered employer account, searches discoverable talent, views evidence, shortlists and invites.
8. Student sees shortlist/invite in dashboard (no email notification).
9. College sees affiliated student progress; admin sees activity and demo evidence.

## 4. Flagship project: SmartMart

Synthetic company: SmartMart Retail, five stores, about 100 products. Generate a deterministic seeded dataset of transactions and inventory snapshots with columns such as date, store_id, product_id, category, quantity_sold, unit_price, unit_cost, stock_on_hand, reorder_level and supplier_lead_days. Include documented planted patterns: slow-moving overstock, near-stockouts, low margins, uneven store performance and seasonal demand. Avoid inconsistent accounting: revenue = units × price; COGS = units × unit cost; gross profit = revenue − COGS. Dataset and business are fictional and must be visibly marked synthetic.

Brief: identify best/worst sellers, stock risks, profit drivers, visualize patterns, recommend prioritized actions with evidence and tradeoffs.

Deliverables: editable analysis table, at least two charts, written business report, cited metrics and recommendation list. Seed two extra project cards as previews only; never imply they are implemented.

## 5. Student project workspace

Layout: professional English UI, task-focused HackerRank clarity with Linear-like visual polish. Sections: project brief; spreadsheet; chart builder; multilingual AI assistant; report editor; progress and submit.

Spreadsheet must support viewing, sorting/filtering and editing relevant cells or derived analysis tables in-app; avoid claiming full Excel parity. Charts must be generated from project data and persist. Report editor supports saved draft and final submission. Auto-save to Supabase with clear save/error states.

AI assistant can converse in English, Hindi, Marathi and other model-supported languages; UI and final report remain English. Backend OpenAI API only. The AI must use actual scoped project data and structured tool actions. Never execute arbitrary model-produced code or SQL. Mutations follow proposal → preview diff → explicit student approval → validated server action → audit event. Reject unsafe/invalid operations; rate-limit calls and cap context/tokens. Handle API failures with retry guidance.

## 6. Evidence capture and evaluation

Record timestamps, prompts, assistant proposals, approvals/rejections, spreadsheet revisions, charts, report versions and submission events. Separate observable events from inference. Avoid claiming to measure genuine independent skill solely from AI interactions.

On submit, produce 3–5 questions grounded in the student's actual analysis. Save answers. Evaluation rubric (0–5 each): analytical correctness, business reasoning, evidence quality, responsible AI use, and viva understanding. Show evidence snippets, strengths, limitations and next steps. Mark score as indicative, not certification or guaranteed employability. Preserve evaluation version and inputs. Prevent model-generated fabricated events or unsupported claims.

## 7. Employer, college and admin

Employer talent discovery: searchable student profile cards, skills/project filters, evidence report detail, shortlist/invite actions, and pipeline status. Employer can post a brief, but the SmartMart flagship remains the only fully supported project execution in this demo; other employer briefs may be displayed as listings, clearly distinguished.

College dashboard: affiliated student count, started/completed projects, report status and invitation activity; read-only and scoped to college.

Admin: overview counts, users by role, project starts/completions, evidence reports, shortlists/invites, sample-data labeling and safe demo reset/seed controls limited to admin. Distinguish demo activity from real registrations.

## 8. Suggested architecture

New GitHub repository: ninelab-mvp (see `docs/DECISIONS.md` D-001: this build lives in `riteshrv3-cmyk/ninelab_iim` instead). Recommended: Next.js + TypeScript + Tailwind CSS + accessible component library; Supabase Auth/Postgres/RLS; Railway web service; OpenAI API via server routes. Prefer simple monolith for 24-hour delivery, not microservices.

Tables (minimum): profiles, colleges, college_invites, projects, project_datasets, project_sessions, worksheet_changes, ai_interactions, charts, report_versions, submissions, viva_questions, viva_answers, evaluations, employer_briefs, shortlists, invitations, activity_events. Use migrations, foreign keys, indexes and RLS. Seed only synthetic SmartMart data and labeled demo records. Never commit secrets. Store API keys in Railway environment variables.

Important: Supabase project and Railway service must be created fresh; no existing integration is assumed. Domain stays separate from ninelab.in.

## 9. Security and reliability acceptance

Real auth with hashed passwords managed by Supabase; protected routes; server-side role checks; RLS tested for cross-user and cross-college isolation. Admin account provisioned securely. OpenAI key never reaches browser. Validate and bound AI actions; sanitize text; enforce request limits and basic abuse protection. If email verification is disabled for demo, document the risk and avoid implying verified identities.

Basic observability: request errors, AI failures, database errors and deployment health. Responsive desktop-first UI; mobile usability where feasible. Accessible labels and empty/error/loading states.

## 10. Priorities and exclusions

- **P0:** auth/roles, SmartMart dataset and workspace, AI proposal/approval, persistence, submission/viva/evaluation, employer discovery/shortlist, deployment, working demo.
- **P1:** college and admin dashboards, basic brief posting, filters, demo evidence export/screenshot checklist.
- **P2/defer:** payments, email notifications, production-scale ATS, complex permissions/consent management, employer verification, live hiring integrations, advanced spreadsheet parity, multiple fully implemented projects, automated placement claims.

## 11. Acceptance tests

- **Student:** new signup/login; start project; inspect synthetic data; ask AI; preview/approve/reject action; edit sheet; save chart/report; refresh and recover state; submit; complete viva; view evidence report.
- **Employer:** self-register; discover completed student; filter; open evidence; shortlist/invite; refresh and see persistent status.
- **Student:** receives in-app invitation status. **College:** sees only affiliated student. **Admin:** sees accurate counters and demo labeling.
- **Security:** student cannot access another private session; employer cannot view private raw traces; public user cannot become admin.
- **Deployment:** Railway URL loads; migrations and env vars work; errors logged; no dependency on ninelab.in.

Completion requires screenshots or test logs plus commit hash and live URL; otherwise mark as unverified.

## 12. Demo and application proof

Prepare a 3–5 minute walkthrough: registration → SmartMart workspace → AI approval → submission/viva → talent report → employer shortlist → college/admin. Capture labeled screenshots and a short screen recording if possible. Evidence is product functionality, not verified traction. List known limitations transparently.

## 13. Open decisions and defaults

Use pragmatic defaults without founder interruption for libraries, layout, schema naming and visual details. Ask founder only for service access/keys, costly or irreversible actions, and material business decisions. If time is short, cut P2 and P1 polish before weakening the P0 end-to-end path.
