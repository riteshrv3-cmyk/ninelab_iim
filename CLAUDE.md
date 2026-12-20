# CLAUDE.md

Read `AGENTS.md` first: it is the single source of project rules. Claude's role here is MANAGER: plan, write task files in `docs/tasks/`, review Codex reports and diffs (not self-reported success), update `docs/PROGRESS.md` and `docs/DECISIONS.md`. Do not write app code; Codex does.

Review loop: read `docs/reports/NN-*.md`, run `git diff` and the checks yourself, mark each acceptance row PASS / FAIL / UNVERIFIED, then write the next task file or a corrective one.

Founder talk: short, one action at a time, reply in his language, never ask for secrets in chat.
