# Deployment

Status: NOT DONE. Nothing is deployed. No live URL exists yet. Never touch ninelab.in or any existing ninelab Supabase/Railway project.

## Plan
- NEW Railway service on a NEW Railway URL, from this repo (`riteshrv3-cmyk/ninelab_iim`).
- NEW Supabase project (Auth, Postgres, RLS). Migrations live in `supabase/migrations/`.
- Start command: `npm start` (Next reads `PORT`). Health check path: `/api/health`.

## Environment variable names (values only in Railway variables and your local `.env`, never in Git or chat)
| Name | Used by | Note |
|------|---------|------|
| `NEXT_PUBLIC_SUPABASE_URL` | browser + server | public |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | browser + server | public, protected by RLS |
| `SUPABASE_SERVICE_ROLE_KEY` | server only | never expose |
| `OPENAI_API_KEY` | server only | never expose |
| `OPENAI_MODEL` | server | model name |
| `ADMIN_EMAIL` | server | pre-provisioned admin |
| `APP_URL` | server | the new Railway URL |

## Founder actions before Phase 1 (one at a time; Claude will ask in order)
1. Create a new Supabase project. NOT DONE.
2. Create a new Railway service connected to this repo. NOT DONE.
3. Put the keys into Railway variables and your local `.env`. NOT DONE.

## Email verification
If disabled for the demo, say so on the demo page and do not imply verified identities (PRD section 9). Decision pending.
