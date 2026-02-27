---
description: Morning review of overnight agent work. Shows PRs, Linear status, and what needs attention.
---

# Morning Review

Give me a concise morning briefing:

1. **Agent session summary** (read `.agent-state.json` if it exists):
   Show: tasks attempted, success/failure count, any notes from failed tasks.
   This tells me at a glance what the overnight queue accomplished.

2. **Crash detection:** If `.agent-state.json` has a non-null `current_task`, flag it prominently:

   > WARNING: Task {id} was started at {started_at} but never completed — likely agent crash.
   > Check branch and Linear ticket status.

   Also query Linear for {{TEAM_NAME}} tickets in "In Progress" status that have NO open PR.
   These are ghost tasks — started but never finished. List them prominently:

   > GHOST TASKS (In Progress with no PR):
   >
   > - {identifier}: {title}

   If no crashes or ghosts are detected, say "No crash artifacts detected."

3. **Open PRs targeting {{DEVELOP_BRANCH}}:**

   ```bash
   gh pr list --base {{DEVELOP_BRANCH}} --state open --json number,title,author,createdAt,additions,deletions
   ```

   For each PR, show: number, title, lines changed, time created.

4. **Linear tickets In Review:**
   Query Linear for {{TEAM_NAME}} issues with status "In Review".
   Show: identifier, title, assignee.

5. **Linear tickets that were moved to Backlog overnight** (agent got stuck):
   Query for recently updated Backlog items and check comments for "blocked" or "moving back".

6. **Summary:** How many PRs to review, how many tasks completed, anything stuck or crashed.

Keep it brief. I'll dig into specific PRs from here.
