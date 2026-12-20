# Decisions

| ID | Date | Decision | Reason | How to reverse |
|----|------|----------|--------|----------------|
| D-001 | 20 Dec 2026 | MVP lives in `riteshrv3-cmyk/ninelab_iim`, not a new `ninelab-mvp` repo (PRD section 8). Founder decision. | Already created and connected; saves time. | Create `ninelab-mvp`, push this history to it. |
| D-002 | 20 Dec 2026 | npm is the package manager. | Installed on the founder's machine (npm 11.19.1, node v24.22.1). | Delete `package-lock.json`, run the other manager. |
| D-003 | 20 Dec 2026 | Claude = manager (plans, task files, reviews); Codex = implementer. Handoff is through repo files: `docs/tasks/` in, `docs/reports/` out. | Founder wants Codex to fetch instructions from the repo, no pasted prompts. | Go back to pasted prompts. |
| D-004 | 20 Dec 2026 | Stack defaults from the PRD: Next.js App Router + TypeScript + Tailwind, Supabase, OpenAI via server routes, Railway, simple monolith. | PRD section 8; fastest path for the 21 Dec demo. | Per-phase; record changes here. |

Codex: add the exact installed versions (node, next, react, tailwindcss, typescript, vitest, playwright) as D-005 after Phase 0.
