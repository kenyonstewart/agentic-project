## Git Workflow

### Branching

- **Default branch:** `develop` — all work branches from and PRs target `develop`
- **`main`:** Release-only. Never commit or PR directly to `main`. Only Kenyon merges `develop` → `main`.
- **Branch naming:** `{type}/BI-{ticket#}-{short-description}`
  - `feature/` — new functionality (Linear label: Feature)
  - `fix/` — bug fixes (Linear label: Bug)
  - `chore/` — refactors, deps, config (Linear label: Chore)
- **Example:** `feature/BI-42-competitor-pricing-table`

### Commits

- Use conventional commits: `feat:`, `fix:`, `chore:`
- Reference Linear ticket: `feat: add competitor pricing table [BI-42]`
- Keep commits atomic — one logical change per commit
- Squash will happen at merge, so commit freely during development

### Pull Requests

- One PR per task. Title format: `feat: Add competitor pricing table [BI-42]`
- PR description must include:
  - **What:** Summary of changes
  - **Why:** Reference to Linear ticket and acceptance criteria
  - **How to test:** Steps to verify the changes work
  - **Deviations:** Any differences from the original task spec and why
- Target `develop` always. Never target `main`.
- Use `gh pr create --base develop` to open PRs

### Rules

- Never rebase or force-push shared branches
- Never merge PRs — only open them. Kenyon merges after review.
- If you encounter merge conflicts with `develop`, stop and comment on the Linear ticket requesting help
- Always pull latest `develop` before creating a new branch

---

## Linear Integration

### Reading Tasks

- Query Linear for tickets with status **Todo** in the **BI Platform** team
- Read the full ticket description including acceptance criteria before starting work
- Check ticket labels to determine which part of the monorepo the work is in:
  - `web-app` → `apps/web/`
  - `supabase` → `packages/supabase/`
  - `pipelines` → `packages/pipelines/`

### Task Lifecycle

1. **Pick up task:** Find the next **Todo** ticket assigned to you or unassigned
2. **Move to In Progress:** Update Linear ticket status to **In Progress**
3. **Comment start:** Leave a comment on the ticket: "Starting work. Branch: `feature/BI-{#}-{desc}`"
4. **Do the work:** Branch, implement, test, commit
5. **Open PR:** Push branch, open PR targeting `develop`
6. **Move to In Review:** Update Linear ticket status to **In Review**
7. **Comment completion:** Leave a comment with the PR link and a summary of what was done
8. **Exit:** Move to the next task or stop if the queue is empty

### When Blocked or Stuck

- If a task is unclear or missing information: move ticket to **Backlog**, leave a comment explaining what clarification is needed, move to the next task
- If implementation fails after reasonable effort: move ticket to **Backlog**, leave a detailed comment explaining what was attempted and what went wrong, move to the next task
- Never mark a ticket **Done** — only Kenyon marks tickets Done after review

### Comments Convention

- Starting: "Starting work. Branch: `feature/BI-42-short-desc`"
- Blocked: "Blocked: [explanation of what's missing or unclear]"
- PR opened: "PR opened: [link]. Summary: [what was implemented]"
- Deviation: "Note: deviated from spec because [reason]. See PR description for details."

---

## Monorepo Structure

```
bi-platform/
  apps/
    web/              # TS/Remix web application
  packages/
    supabase/         # Migrations, edge functions, pgmq workflows
    pipelines/        # Python/Modal extraction and processing
  docs/               # Cross-cutting architecture docs, ADRs
  CLAUDE.md           # This file
  CONVENTIONS.md      # Coding standards
```

- Each package has its own README.md with setup instructions and patterns
- Cross-cutting documentation lives in `docs/`
- Shared types or contracts between packages are documented in `docs/`

### Working Directories

Git operations (branch, commit, push, PR) run from the repo root.

Build, test, and dev commands run from the package directory:

- **Web app:** `cd apps/web` for `npm run dev`, `npm run build`, `npm run check`
- **Supabase:** `cd packages/supabase` or from root: `npx supabase --workdir packages/supabase`
- **Pipelines:** `cd packages/pipelines` for Python/Modal commands

Always return to repo root for git operations after running package-scoped commands.

---

## Safety Gates

### Auto-approved (do these without asking)

- Read any file
- Run tests
- Run linters
- Git operations (branch, commit, push)
- Open pull requests
- Update Linear ticket status and comments
- Install dependencies listed in package.json or requirements.txt

### Require confirmation (stop and ask via Linear comment)

- Database migrations that drop tables or columns
- Changes to authentication or authorization logic
- Modifications to production environment config
- Adding new external service dependencies not in the current stack
- Any change that affects billing or payments
- Changes to CI/CD pipeline configuration

### Never do (prohibited)

- Merge pull requests
- Push to `main` or `develop` directly
- Deploy to any environment
- Delete branches other than your own feature branch
- Modify .env files with real credentials
- Run commands against production databases
