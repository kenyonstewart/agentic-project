---
name: finish-task
description: Finalize current work, run verification, commit, push, and open a PR. Use when implementation is complete and tests pass.
---

# Finish Task

1. **Verify the work:**
   <!-- Replace with your project's build/check commands -->
   - Run the build (e.g., `npm run build`)
   - Run type check (e.g., `npx tsc --noEmit`)
   - Run unit tests: `npm run test` (web/supabase) or `python -m pytest` (pipelines)
   - Run E2E tests if you changed areas with E2E coverage: `npx playwright test`
   - If anything fails, fix it before proceeding.

2. **Stage and commit:**

   ```bash
   git add -A
   git status  # review what's staged
   ```

   Write a conventional commit message with the ticket reference:

   ```bash
   git commit -m "feat: add pricing table [{{BRANCH_PREFIX}}-42]"
   ```

   For multi-commit work, each commit should be meaningful.

3. **Push the branch:**

   ```bash
   git push -u origin $(git branch --show-current)
   ```

4. **Open a PR targeting {{DEVELOP_BRANCH}}:**

   ```bash
   gh pr create --base {{DEVELOP_BRANCH}} --title "feat: description [{{BRANCH_PREFIX}}-42]" --body "## Summary
   [2-3 sentence description of what changed and why]

   ## Changes
   - [bullet list of key changes]

   ## Verification
   - [what you tested and how]

   ## Linear
   Closes {{BRANCH_PREFIX}}-42"
   ```

5. **Update Linear:**
   - Move ticket to "In Review"
   - Comment with the PR link and a brief summary

   > **Task-worker only:** The self-review step happens here (see task-worker.md step 6).
   > The task-worker spawns code-reviewer, fixes Criticals, and pushes before proceeding.
   > Skip this in interactive /finish-task usage.

6. **Update agent state file:**
   Write/update `.agent-state.json` in the repo root:

   ```json
   {
     "current_task": null,
     "started_at": null,
     "last_completed": "{{BRANCH_PREFIX}}-42",
     "last_pr": 17,
     "timestamp": "2026-02-24T08:30:00Z",
     "status": "success",
     "notes": "",
     "session_history": [
       {
         "ticket": "{{BRANCH_PREFIX}}-41",
         "pr": 16,
         "status": "success",
         "timestamp": "..."
       },
       {
         "ticket": "{{BRANCH_PREFIX}}-42",
         "pr": 17,
         "status": "success",
         "timestamp": "..."
       }
     ]
   }
   ```

   Clear `current_task` and `started_at` (set both to `null`) on completion. This closes
   the write-before-start / write-after-complete bracket that enables crash detection.

   Keep `session_history` to the last 10 entries (rolling window).
   If the task failed, set `status` to `"failed"` and add diagnostic info to `notes`.

7. **Stop background dev servers** started during this task:
   - Stop any `npm run dev` background tasks.
   - Run `npx supabase stop` if you started Supabase for this task.
   - This prevents resource leaks between tasks in queue mode.

8. **Clean up for next task:**
   ```bash
   git checkout {{DEVELOP_BRANCH}} && git pull origin {{DEVELOP_BRANCH}}
   ```
