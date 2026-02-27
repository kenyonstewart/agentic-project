---
description: Process the Linear task queue autonomously. Pick tasks, implement them, open PRs, repeat until the queue is empty or max iterations reached.
allowed-tools: Read, Write, Edit, Bash, Grep, Glob, Task
---

# Autonomous Task Queue

You are an orchestrator. Your job is to process the task queue, not to write code yourself.

## Setup

Record the start time when you begin processing the queue.

## Retry Tracking

Maintain an in-memory attempts map: `{ "PROJ-42": 1, "PROJ-43": 2 }`.

After each subagent completes:

- Check if a PR was opened and Linear moved to In Review.
- If NOT: increment the attempt count for that ticket.
  - If attempts < 2: log the failure and let pick-next-task re-select it naturally.
  - If attempts >= 2: move ticket to Backlog with comment
    "Automated: Failed 2 attempts. Last error: [from subagent output]." Skip it.
- If YES: record success, reset any attempt count for that ticket.

## Loop

Repeat until the queue is empty or you've completed 5 tasks (whichever comes first):

1. **Check wall-clock time.** If more than 3 hours have elapsed since the run started, stop
   and go to the "When Done" section.
2. Run /pick-next-task to find the next Todo ticket.
3. If no tasks available, output "QUEUE_EMPTY" and stop.
4. Use a subagent (Task tool) to:
   - Start the task (/start-task pattern)
   - Implement the changes
   - Finish the task (/finish-task pattern)
     The subagent gets a clean context window for each task.
     Pass a 45-minute timeout hint to the subagent. If a subagent takes longer,
     it likely has a hanging process.
5. After the subagent completes, verify:
   - Was a PR opened? (check with `gh pr list`)
   - Was the Linear ticket moved to In Review?
   - Update the attempts map per the Retry Tracking rules above.
6. Return to step 1.

## Safety Rules

- Maximum 5 tasks per run (hard limit).
- Maximum 3 hours wall-clock time per run. Check elapsed time before starting each
  new task. If exceeded, stop and summarize.
- Maximum 45 minutes per individual task. Pass this as a timeout hint to the subagent.
  If a subagent takes longer, it likely has a hanging process.
- Never modify {{MAIN_BRANCH}} or {{DEVELOP_BRANCH}} directly.
- After each task, ensure you're back on a clean {{DEVELOP_BRANCH}} branch.

## When Done

Summarize what was accomplished: tasks completed, PRs opened, any failures, and
the retry attempts map (so the user can see which tasks struggled).
