---
name: pick-next-task
description: Query Linear for the next available, unblocked Todo task in the team. Use when starting work or when the current task is complete.
---

# Pick Next Task

1. **Read session state** from `.agent-state.json` (if it exists) to understand what happened last:
   - Last completed ticket, PR number, any notes about issues
   - Use this to avoid re-picking a just-completed task and to understand recent codebase changes
2. Query Linear for issues in the **{{TEAM_NAME}}** team with status "Todo", ordered by priority (Urgent > High > Medium > Low), then by creation date (oldest first).
   - Query across all projects within the team — do not filter by a specific Linear project.
3. **Filter out blocked tickets:** For each candidate, check if it has unresolved "blocked by" relations (i.e., blocking issues not in Done status). Skip blocked tickets silently.
4. If no unblocked Todo tasks exist, report differently based on the situation:
   - If no Todo tasks at all: "Queue empty — no actionable tasks available." Stop.
   - If tasks exist but all are blocked: "Queue blocked — N tasks waiting on dependencies." List what's blocking them. Stop.
5. Display the task: identifier, title, priority, and first 3 lines of description.
6. If running autonomously (in a queue loop), automatically proceed to start the task.
7. If running interactively, ask the user if they want to start this task.
