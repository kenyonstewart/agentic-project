---
name: commit-push-pr
description: Quick workflow to commit current changes, push, and open a PR. For use during interactive sessions when you want to ship what you have.
---

# Commit, Push, PR

Capture current state and context quickly:

```bash
# Pre-compute context
BRANCH=$(git branch --show-current)
TICKET=$(echo $BRANCH | grep -oE '{{BRANCH_PREFIX}}-[0-9]+' || echo "no-ticket")
DIFF_STAT=$(git diff --stat HEAD)
CHANGED_FILES=$(git diff --name-only HEAD)
```

1. Show the diff stat and changed files to the user.
2. Write a conventional commit message based on the changes.
   - Include the ticket reference if found in the branch name.
3. Stage all changes, commit, push.
4. Open a PR targeting {{DEVELOP_BRANCH}} with a clear description.
5. If a Linear ticket is associated, move it to In Review and comment with the PR link.
