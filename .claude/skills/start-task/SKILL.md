---
name: start-task
description: Begin working on a Linear ticket. Moves it to In Progress, creates a feature branch from the integration branch, and comments on the ticket. Use after picking a task.
---

# Start Task

Given a Linear ticket identifier (e.g., {{BRANCH_PREFIX}}-42):

1. Read the full ticket description and acceptance criteria from Linear.
2. Move the ticket to "In Progress" status.
3. Comment on the ticket: "Starting work. Branch: {type}/{{BRANCH_PREFIX}}-{number}-{short-desc}"
4. Ensure local {{DEVELOP_BRANCH}} branch is up to date:
   ```bash
   git checkout {{DEVELOP_BRANCH}} && git pull origin {{DEVELOP_BRANCH}}
   ```
5. **Verify clean starting state before touching anything:**

   ```bash
   # Replace with your project's build/check commands
   # Example: cd apps/web && npm run build
   # Example: cd apps/web && npx tsc --noEmit
   ```

   If verification fails: STOP. Do not proceed. Move the ticket back to Todo, comment
   "Blocked: {{DEVELOP_BRANCH}} branch has build/type errors — requires manual fix before
   agent work can continue." Then run /pick-next-task.

   > This step is critical for overnight queues where tasks run sequentially.
   > A previous agent's merged PR may have introduced regressions. Never stack
   > broken code on broken code.

6. Create and checkout a new branch:
   ```bash
   git checkout -b feature/{{BRANCH_PREFIX}}-{number}-{short-desc}
   ```
   Use `fix/` prefix for bug tickets, `chore/` for maintenance.
7. **Start dev servers needed for your work area as background tasks:**
   - Working in `apps/web/`? Start `npm run dev` as a background task (if not already running).
   - Working in `packages/supabase/`? Run `npx supabase status` — if not running, start `npx supabase start`.
   - Check if processes are already running before starting duplicates.
8. Read CONVENTIONS.md and the relevant module README to refresh on coding standards.
9. Begin implementation based on the ticket description.

If the ticket description is too vague to implement:

- Specifically, check for: What/Bug section, file paths (Where), Acceptance Criteria, and Verification commands
- If any required section is missing, move the ticket back to Backlog
- Comment: "Missing required spec sections: [list what's missing]. See task spec templates in CLAUDE.md."
- Run /pick-next-task to get the next one
