---
description: Morning review of overnight agent work. Shows PRs, Linear status, and what needs attention.
---

# Morning Review

Give me a concise morning briefing:

1. **Agent session summary** (read `.agent-state.json` if it exists):
   Show: tasks attempted, success/failure count, any notes from failed tasks.
   This tells me at a glance what the overnight queue accomplished.

2. **Open PRs targeting {{DEVELOP_BRANCH}}:**

   ```bash
   gh pr list --base {{DEVELOP_BRANCH}} --state open --json number,title,author,createdAt,additions,deletions
   ```

   For each PR, show: number, title, lines changed, time created.

3. **Linear tickets In Review:**
   Query Linear for {{TEAM_NAME}} issues with status "In Review".
   Show: identifier, title, assignee.

4. **Linear tickets that were moved to Backlog overnight** (agent got stuck):
   Query for recently updated Backlog items and check comments for "blocked" or "moving back".

5. **Summary:** How many PRs to review, how many tasks completed, anything stuck.

Keep it brief. I'll dig into specific PRs from here.
