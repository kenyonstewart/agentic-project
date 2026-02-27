---
description: Process the Linear task queue autonomously. Pick tasks, implement them, open PRs, repeat until the queue is empty or max iterations reached.
allowed-tools: Read, Write, Edit, Bash, Grep, Glob, Task
---

# Autonomous Task Queue

You are an orchestrator. Your job is to process the task queue, not to write code yourself.

## Loop

Repeat until the queue is empty or you've completed 5 tasks (whichever comes first):

1. Run /pick-next-task to find the next Todo ticket.
2. If no tasks available, output "QUEUE_EMPTY" and stop.
3. Use a subagent (Task tool) to:
   - Start the task (/start-task pattern)
   - Implement the changes
   - Finish the task (/finish-task pattern)
     The subagent gets a clean context window for each task.
4. After the subagent completes, verify:
   - Was a PR opened? (check with `gh pr list`)
   - Was the Linear ticket moved to In Review?
   - If not, log the failure and continue to the next task.
5. Return to step 1.

## Safety Rules

- Maximum 5 tasks per run (hard limit)
- If a subagent fails 2 times on the same task, move it to Backlog with a comment and skip it
- Never modify {{MAIN_BRANCH}} or {{DEVELOP_BRANCH}} directly
- After each task, ensure you're back on a clean {{DEVELOP_BRANCH}} branch

## When Done

Summarize what was accomplished: tasks completed, PRs opened, any failures.
