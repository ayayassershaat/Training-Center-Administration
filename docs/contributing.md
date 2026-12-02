# Contributing & Git Workflow

This repository uses a branch-and-Pull-Request workflow to keep `main` clean and
reviewable.

## Rules

1. **Preserve [`../PRD.md`](../PRD.md):** Treat `PRD.md` as the source of truth; document derived summaries in `docs/` and keep requirement tags (`[CONFIRMED]`, `[PROPOSED]`, `[OPEN]`) accurate.
2. **Never commit secrets:** Keep `.env` files, API keys, credentials, and private student/financial exports out of Git.
3. **Branch from `main`:**
   - Documentation updates: `docs/<short-topic>` (e.g., `docs/update-open-questions`)
   - Features/fixes (future): `feat/<short-topic>` or `fix/<short-topic>`
4. **Keep commits focused and clear:**
   - Example: `docs: add roles and permissions summary`
   - Example: `docs: update open questions after Phase 0 review`
5. **Open a Pull Request:**
   - Target `main`.
   - Summarize what changed and why.
   - Check the **Files changed** diff before requesting review or merging.
