# Test plan

Source: `docs/PRD.md` section 11. Status is PASS / FAIL / UNVERIFIED only. Completion needs screenshots or test logs plus commit hash and live URL.

## Automated commands (after Phase 0)
`npm run lint` | `npm run typecheck` | `npm run test` | `npm run build` | `npm run check` | `npm run test:e2e`

## Checklist
| # | Area | Test | Status |
|---|------|------|--------|
| S1 | Student | New signup and login | UNVERIFIED |
| S2 | Student | Start SmartMart, inspect synthetic data | UNVERIFIED |
| S3 | Student | Ask AI; preview, approve and reject an action | UNVERIFIED |
| S4 | Student | Edit sheet; save chart and report | UNVERIFIED |
| S5 | Student | Refresh and recover state | UNVERIFIED |
| S6 | Student | Submit, complete viva, view evidence report | UNVERIFIED |
| E1 | Employer | Self-register; discover a completed student; filter | UNVERIFIED |
| E2 | Employer | Open evidence; shortlist and invite; refresh and status persists | UNVERIFIED |
| S7 | Student | Sees in-app invitation status | UNVERIFIED |
| C1 | College | Sees only affiliated students | UNVERIFIED |
| A1 | Admin | Accurate counters and demo labeling | UNVERIFIED |
| X1 | Security | Student cannot access another student's private session | UNVERIFIED |
| X2 | Security | Employer cannot view raw AI traces | UNVERIFIED |
| X3 | Security | Public user cannot become admin | UNVERIFIED |
| X4 | Security | OpenAI key never reaches the browser | UNVERIFIED |
| D1 | Deploy | Railway URL loads; migrations and env vars work; errors logged; no ninelab.in dependency | UNVERIFIED |
