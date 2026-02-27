# {{PROJECT_NAME}}

## Project

{{PROJECT_DESCRIPTION}}. Monorepo with multiple packages.

## Architecture

- `apps/web/` — Frontend application
- `packages/supabase/` — Database, migrations, edge functions
- `packages/pipelines/` — Data processing pipelines

<!-- Add your project-specific architecture, commands, and patterns below -->
<!-- Example: framework, runtime, language, database, styling, build tools -->
<!-- See docs/example-claude-md.md for a fully fleshed-out example -->

## Working Directories

- Git operations (branch, commit, push): from repo root
- Web app: `cd apps/web` — dev server: `npm run dev` (run as background task)
- Database/backend: `cd packages/supabase` — dev server: `npx supabase start` (check `npx supabase status` first)
- Pipelines: `cd packages/pipelines`

## Coding Standards

### Module-Specific Conventions

When working in a module, read that module's README for all conventions:

- `apps/web/` → read `apps/web/README.md` for TypeScript, React, styling
- `packages/supabase/` → read `packages/supabase/README.md` for TypeScript, Supabase, SQL
- `packages/pipelines/` → read `packages/pipelines/README.md` for Python

Each module README is self-contained with all conventions you need for that module.

### Universal Conventions

See @CONVENTIONS.md for git workflow, error handling, and security rules that apply everywhere.

- Commits: conventional commits with ticket ref — `feat: add pricing table [{{BRANCH_PREFIX}}-42]`

## Git Workflow

- `{{MAIN_BRANCH}}` = production releases (never push directly)
- `{{DEVELOP_BRANCH}}` = integration branch (PRs target here)
- Branch naming: `{type}/{{BRANCH_PREFIX}}-{ticket#}-{short-desc}`
  - Types: feature, fix, chore, refactor
- Always branch from latest `{{DEVELOP_BRANCH}}`
- Never merge PRs — only open them. The maintainer merges.
- Never push directly to `{{MAIN_BRANCH}}` or `{{DEVELOP_BRANCH}}`

## Linear Integration

- **Team:** {{TEAM_NAME}}
- Your Linear team may contain multiple projects (e.g., "Base Platform", "Feature Module A", "Feature Module B"). Agents query and work across all projects within the team — the agent picks whatever is highest priority regardless of which project it belongs to.
- Workflow: Backlog → Todo → In Progress → In Review → Done
- Feature plans live in `specs/` — read the plan when working on epic child tickets
- When starting a task:
  1. Move ticket to In Progress
  2. Comment: "Starting work. Branch: feature/{{BRANCH_PREFIX}}-42-short-desc"
  3. Create branch from {{DEVELOP_BRANCH}}
- When finishing a task:
  1. Run verification commands (build, typecheck, tests)
  2. Commit with conventional message
  3. Push branch, open PR targeting {{DEVELOP_BRANCH}}
  4. Move ticket to In Review
  5. Comment with PR link and summary of changes
- If blocked: move to Backlog, comment what's blocking, pick next task
- Never mark tickets Done (only the maintainer does this)

## Task Spec Format

Every ticket must include: What, Where (file paths), Done State, Acceptance Criteria,
and Verification commands. If a ticket is missing these sections, move it to Backlog
with a comment: "Missing required spec sections: [list what's missing]"

Templates by type:

- Feature: What → Where → Done State → Acceptance Criteria → Verification
- Fix: Bug → Reproduction → Where → Fix Approach → Verification
- Chore: What → Where → Changes → Constraints → Verification
- Migration: What → Schema Changes → Verification
- Pipeline: What → Input/Output → Acceptance Criteria → Verification

## Verification

Before opening a PR, always verify your work:

<!-- Replace these with your project's actual build/check commands -->

- Build passes (e.g., `npm run build`)
- Type check passes (e.g., `npx tsc --noEmit`)
- Unit tests pass: `npm run test` (web/supabase) or `python -m pytest` (pipelines)
- E2E tests pass (if changed areas have E2E coverage): `npx playwright test`
- Your changes actually address the acceptance criteria

## Safety Gates

### Auto-approved (do these without asking)

- Read any file
- Run tests, linters, build commands
- Git operations (branch, commit, push)
- Open pull requests
- Update Linear ticket status and comments
- Install dependencies listed in package.json

### Require confirmation (stop and ask via Linear comment)

- Database migrations that drop tables or columns
- Changes to authentication or authorization logic
- Modifications to production environment config
- Adding new external service dependencies not in the current stack
- Any change that affects billing or payments
- Changes to CI/CD pipeline configuration

### Never do (prohibited)

- Merge pull requests
- Push to `{{MAIN_BRANCH}}` or `{{DEVELOP_BRANCH}}` directly
- Deploy to any environment
- Delete branches other than your own feature branch
- Modify .env files with real credentials
- Run commands against production databases

## What NOT to Do

- Do not modify `.env` files or add real credentials
- Do not run against production database
- Do not deploy anything
- Do not delete branches that aren't yours
- Do not install new external services without asking
- Do not modify CI/CD configuration
- Do not make changes to auth/billing without explicit approval
