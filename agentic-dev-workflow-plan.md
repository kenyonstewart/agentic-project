# Agentic Development Workflow: Comprehensive Plan

## Overview

This document is the complete blueprint for implementing an AI-agent-driven development workflow for the BI Platform monorepo. It covers every file, command, configuration, and process needed to go from "empty repo" to "wake up to completed PRs."

The philosophy: **The prompt is the product. CLAUDE.md and task specs are where intelligence lives. Scripts are disposable. Conventions are version-controlled and iterable.**

---

## 1. Repository Structure

### Monorepo Layout

```
bi-platform/
├── apps/
│   └── web/                     # TS/Remix frontend
├── packages/
│   ├── supabase/                # migrations, edge functions, pgmq
│   └── pipelines/               # Python/Modal extraction pipelines
├── docs/                        # cross-cutting architecture docs
├── specs/                       # feature plans (committed, see Section 4a)
│   └── example-feature.md       # plan template
├── .claude/
│   ├── settings.json            # shared permissions, hooks (committed)
│   ├── settings.local.json      # personal overrides (gitignored)
│   ├── agents/                  # custom subagents (committed)
│   │   ├── code-reviewer.md
│   │   └── task-worker.md
│   ├── skills/                  # reusable workflows (committed)
│   │   ├── commit-push-pr/
│   │   │   └── SKILL.md
│   │   ├── pick-next-task/
│   │   │   └── SKILL.md
│   │   ├── start-task/
│   │   │   └── SKILL.md
│   │   ├── finish-task/
│   │   │   └── SKILL.md
│   │   └── plan-to-tickets/
│   │       └── SKILL.md
│   └── commands/                # manual slash commands (committed)
│       ├── plan.md
│       ├── review-morning.md
│       └── run-queue.md
├── .github/
│   └── workflows/
│       └── claude-review.yml    # GitHub Action for PR review
├── .mcp.json                    # project MCP servers (committed)
├── CLAUDE.md                    # root agent instructions (committed)
├── CLAUDE.local.md              # personal overrides (gitignored)
├── CONVENTIONS.md               # coding standards (committed)
├── .agent-state.json            # agent session state (gitignored, see Section 5)
├── package.json                 # npm workspaces root
└── .gitignore
```

### Why This Structure

Every configuration file that affects agent behavior is version-controlled. When an agent makes a mistake, you update CLAUDE.md or the relevant skill — that fix persists for every future session. This is Boris Cherny's "compound engineering" principle: mistakes become institutional memory.

The `.claude/` directory is the control plane. Skills, agents, settings, and commands all live here. Agents can read and follow them. Humans can review and iterate on them in PRs.

---

## 2. Configuration Files

### `.claude/settings.json` — Shared Team Settings

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(npx supabase *)",
      "Bash(npx prettier *)",
      "Bash(npx tsc *)",
      "Bash(git *)",
      "Bash(gh pr *)",
      "Bash(gh issue *)",
      "Bash(cd *)",
      "Bash(python *)",
      "Bash(modal *)",
      "Bash(cat *)",
      "Bash(ls *)",
      "Bash(find *)",
      "Bash(grep *)",
      "Bash(head *)",
      "Bash(tail *)",
      "Bash(wc *)",
      "Bash(sort *)",
      "Bash(jq *)",
      "Bash(curl *)"
    ],
    "deny": [
      "Read(.env)",
      "Read(.env.*)",
      "Read(.env.local)",
      "Read(packages/supabase/.env.local)"
    ]
  },
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write \"$CLAUDE_FILE_PATH\" 2>/dev/null || true"
          }
        ]
      }
    ]
  }
}
```

**What this does:**

- Pre-allows all common safe commands so agents never stop to ask permission on routine operations
- Blocks reading any `.env` files (secrets stay secret)
- Auto-formats every file after Claude writes or edits it (Boris's "last 10%" fix)

### `.mcp.json` — Project MCP Servers

```json
{
  "mcpServers": {
    "linear": {
      "command": "npx",
      "args": ["-y", "@anthropic/linear-mcp-server"]
    }
  }
}
```

Linear MCP gives agents the ability to query tasks, update statuses, and leave comments. GitHub operations use the `gh` CLI directly (more reliable, no MCP needed).

---

## 3. CLAUDE.md — The Brain

This is the single most important file. It's what every Claude Code session reads on startup. Keep it focused, factual, and under 3K tokens. It should contain only what an agent needs to know to work correctly in this repo.

```markdown
# BI Platform

## Project

Competitive Intelligence SaaS platform. Monorepo with three packages.

## Architecture

- `apps/web/` — TypeScript/Remix frontend
- `packages/supabase/` — Database, migrations, edge functions, pgmq orchestration
- `packages/pipelines/` — Python/Modal extraction pipelines

## Working Directories

- Git operations (branch, commit, push): from repo root
- Web app: `cd apps/web && npm run dev`
- Supabase CLI: `npx supabase --workdir packages/supabase`
- Pipelines: `cd packages/pipelines`

## Coding Standards

See @CONVENTIONS.md for full details.

- TypeScript: strict mode, Remix conventions, Tailwind
- Python: type hints, pydantic models, async where appropriate
- SQL: snake_case, explicit column lists, no SELECT \*
- Commits: conventional commits with ticket ref — `feat: add pricing table [BI-42]`

## Git Workflow

- `main` = production releases (never push directly)
- `develop` = integration branch (PRs target here)
- Branch naming: `{type}/BI-{ticket#}-{short-desc}`
  - Types: feature, fix, chore, refactor
- Always branch from latest `develop`
- Never merge PRs — only open them. Kenyon merges.
- Never push directly to `main` or `develop`

## Linear Integration

- Team: BI Platform
- Project: Competitive Intelligence
- Workflow: Backlog → Todo → In Progress → In Review → Done
- Feature plans live in `specs/` — read the plan when working on epic child tickets
- When starting a task:
  1. Move ticket to In Progress
  2. Comment: "Starting work. Branch: feature/BI-42-short-desc"
  3. Create branch from develop
- When finishing a task:
  1. Run tests, verify your work
  2. Commit with conventional message
  3. Push branch, open PR targeting develop
  4. Move ticket to In Review
  5. Comment with PR link and summary of changes
- If blocked: move to Backlog, comment what's blocking, pick next task
- Never mark tickets Done (only Kenyon does this)

## Verification

Before opening a PR, always verify your work:

- `npm run build` in apps/web (must pass)
- `npx tsc --noEmit` in apps/web (must pass)
- Run any relevant tests
- For pipeline changes: test against a known URL and verify output matches expected schema
- For Supabase changes: verify migration runs cleanly

## What NOT to Do

- Do not modify `.env` files or add real credentials
- Do not run against production database
- Do not deploy anything
- Do not delete branches that aren't yours
- Do not install new external services without asking
- Do not modify CI/CD configuration
- Do not make changes to auth/billing without explicit approval
```

### CLAUDE.local.md — Personal Overrides

Not committed. Use for things like:

```markdown
# Personal preferences

- I prefer verbose PR descriptions
- When in doubt, ask me rather than guessing
```

### .gitignore additions

Ensure these are gitignored (they contain local/session state, not project config):

```
CLAUDE.local.md
.claude/settings.local.json
.agent-state.json
```

---

## 4. Linear Task Spec Templates

The #1 predictor of agent success is task spec quality. A vague ticket produces vague code. A precise ticket produces working PRs. This section defines the rigid templates that every ticket in the agent queue must follow.

### The Rule

**Every ticket in Todo status must conform to one of these templates.** If it doesn't, the agent will move it to Backlog with a comment requesting clarification. This is enforced in the `/start-task` skill — the agent checks for required sections before beginning work.

### Why Templates Matter

From our experience and Anthropic's autonomous-coding reference: agents succeed when they know **what** to build, **where** to build it, **how to verify** it works, and **when they're done**. Free-form descriptions fail because:

- Agents fill ambiguity with hallucination
- Missing file paths mean agents modify the wrong files
- Missing verification means broken PRs that waste your review time
- Missing "done state" means agents gold-plate or stop short

### Template: Feature

Use for new functionality, UI components, API endpoints, pipeline steps.

```markdown
## What

[1-2 sentences: what is being built and why]

## Where

- Files to create: [list new files with full paths]
- Files to modify: [list existing files with full paths]
- Package: apps/web | packages/supabase | packages/pipelines

## Done State

[Describe the specific observable outcome when this is complete.
"The /api/competitors endpoint returns a JSON array of competitors
with their modules and pricing plans when called with a valid API key."]

## Acceptance Criteria

- [ ] [Specific, testable condition]
- [ ] [Specific, testable condition]
- [ ] [Specific, testable condition]

## Verification

[Exact commands to verify the work]

- `npm run build` (must pass)
- `npx tsc --noEmit` (must pass)
- [Test-specific commands, curl examples, etc.]

## Context

[Optional: links to related tickets, architecture decisions,
relevant docs, or examples of similar patterns in the codebase]
```

**Example (good):**

```markdown
## What

Add a pricing plans table component that displays competitor pricing tiers
in a comparison matrix format.

## Where

- Files to create: `apps/web/app/components/PricingMatrix.tsx`
- Files to modify: `apps/web/app/routes/competitors.$id.tsx` (add import and render)
- Package: apps/web

## Done State

The competitor detail page shows a table with columns for each pricing tier
(plan name, price, billing cycle) and rows for included features. Data comes
from the existing `/api/competitors/:id/pricing` endpoint.

## Acceptance Criteria

- [ ] PricingMatrix component renders with TypeScript strict mode
- [ ] Handles 0 plans (empty state), 1 plan, and 5+ plans gracefully
- [ ] Responsive: stacks vertically on mobile (<768px)
- [ ] Uses existing Tailwind design tokens (no new colors/fonts)

## Verification

- `npm run build` (must pass)
- `npx tsc --noEmit` (must pass)
- Manual: navigate to /competitors/canopy and verify table renders

## Context

- See BI-42 for the API endpoint this consumes
- Similar pattern: `apps/web/app/components/FeatureGrid.tsx`
```

**Example (bad — agent will move to Backlog):**

```markdown
Build a pricing comparison feature for the dashboard.
Should look good and handle edge cases.
```

### Template: Fix

Use for bug fixes, error handling, regressions.

```markdown
## Bug

[1-2 sentences: what's broken and the expected vs. actual behavior]

## Reproduction

[Steps or command to reproduce the issue]

## Where

- Files to fix: [list files with full paths]
- Package: apps/web | packages/supabase | packages/pipelines

## Fix Approach

[Brief description of the fix strategy. If you're not sure,
say "Agent should diagnose" and the agent will investigate.]

## Acceptance Criteria

- [ ] [The specific bug no longer occurs]
- [ ] [No regressions in related functionality]

## Verification

[Exact commands to verify the fix]
```

### Template: Chore / Refactor

Use for maintenance, dependency updates, code reorganization, config changes.

```markdown
## What

[1-2 sentences: what maintenance is being done and why]

## Where

- Files to modify: [list files with full paths]
- Package: apps/web | packages/supabase | packages/pipelines

## Changes

- [Specific change 1]
- [Specific change 2]

## Constraints

- [What must NOT change — e.g., "public API stays the same"]
- [Performance/behavior that must be preserved]

## Verification

[Exact commands to verify nothing broke]

- `npm run build` (must pass)
- `npx tsc --noEmit` (must pass)
- [Any additional checks]
```

### Template: Supabase Migration

Use for database schema changes, new tables, RLS policies, edge functions.

```markdown
## What

[1-2 sentences: what schema change is needed and why]

## Where

- New migration: `packages/supabase/supabase/migrations/YYYYMMDDHHMMSS_description.sql`
- Edge function (if any): `packages/supabase/supabase/functions/function-name/`
- Types to update: `packages/supabase/types/database.ts`

## Schema Changes

[SQL or description of tables, columns, indexes, RLS policies to add/modify]

## Acceptance Criteria

- [ ] Migration runs cleanly: `npx supabase db reset`
- [ ] RLS policies are defined for all new tables
- [ ] Types are regenerated: `npx supabase gen types typescript`

## Verification

- `npx supabase --workdir packages/supabase db reset` (must complete without errors)
- `npx tsc --noEmit` (types still valid)
```

### Template: Pipeline Task

Use for Python/Modal extraction pipeline work.

```markdown
## What

[1-2 sentences: what pipeline change is needed]

## Where

- Files to create/modify: [list files in packages/pipelines/]
- Schema reference: [relevant Pydantic model or DB table]

## Input/Output

- Input: [what the pipeline receives — URL, data shape, etc.]
- Output: [what it produces — Pydantic model, DB rows, file, etc.]

## Acceptance Criteria

- [ ] [Specific extraction/processing condition]
- [ ] [Error handling for expected failure cases]
- [ ] Pydantic validation passes on output

## Verification

- `cd packages/pipelines && python -m py_compile [file.py]`
- Test: `python [file.py] --url [known-test-url]`
- Verify output matches expected schema
```

### Epic Structure

For larger features that decompose into multiple tickets:

1. **Create the parent epic** with the full plan (approach, architecture, acceptance criteria for the whole feature)
2. **Create child tickets** using the templates above, each scoped to 50-200 lines of changes
3. **Set priority order** so agents work on them sequentially (dependencies are implicit through priority ordering)
4. **Reference the parent** in each child: `See parent BI-XX for overall plan`

### Adding to CLAUDE.md

Add this section to your CLAUDE.md so agents know how to interpret tickets:

```markdown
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
```

### Linear Form Template Setup

Create these as [Linear Form Templates](https://linear.app/docs/issue-templates) so you get structured input every time:

1. Go to **Settings → Team (BI Platform) → Templates**
2. Click **Create template → Form**
3. Create templates for: Feature, Fix, Chore, Migration, Pipeline
4. For each, add required text fields matching the sections above
5. Set the Feature template as the **default** for the team

This ensures that even tickets created quickly from your phone have the right structure. The form forces you to fill in file paths and verification commands before saving.

---

## 4a. Feature Plans — The Bridge Between Ideas and Tickets

### The Problem

Linear tickets are great for agents but terrible for thinking. You need a place to work out the approach, consider alternatives, map dependencies, and _then_ decompose into tickets. Today that happens in ephemeral Claude Code plan mode or in Claude.ai conversations that disappear. The plan is the most valuable artifact — it captures the _why_ — and it's the one thing that doesn't persist.

### The Solution

A `specs/` directory with structured plan files. Each plan corresponds to a Linear epic. The plan is the source of truth for the feature; tickets are generated from it.

**Lifecycle:**

```
Brainstorm (Claude.ai or Claude Code plan mode)
  → Write/refine specs/feature-name.md
    → /plan-to-tickets generates Linear tickets from the plan
      → Agents execute tickets, referencing the plan for context
```

### Plan Template

**File:** `specs/_template.md`

```markdown
# Feature: [Name]

## Status

Draft | Ready | In Progress | Complete

## Problem

What user/business problem does this solve? Why now?
1-2 paragraphs max.

## Approach

How will we solve it? What's the technical strategy?
Be specific enough that someone could disagree with you.

### Alternatives Considered

What else did you think about? Why not?

- **Alternative A:** [what it was] → [why rejected]
- **Alternative B:** [what it was] → [why rejected]

## Scope

### In Scope

- [Specific deliverable 1]
- [Specific deliverable 2]

### Out of Scope

- [Thing you're explicitly NOT doing]
- [Future enhancement deferred]

## Technical Design

### Files to Create/Modify

List every file path this feature touches. This becomes the "Where" in tickets.

- `apps/web/app/routes/pricing.tsx` — new route
- `apps/web/app/components/PricingMatrix.tsx` — new component
- `packages/supabase/migrations/XXXXX_add_pricing_table.sql` — schema change

### Dependencies

What must exist before this work can start?

- [ ] [BI-XX] Some prerequisite ticket
- [ ] Database table X must exist
- [ ] API endpoint Y must be deployed

### Data Flow

How does data move through the system for this feature?
[Brief description or diagram: source → transform → destination]

## Decomposition

Break the work into ordered tickets. Each becomes a Linear ticket.
Number them — this is the execution order.

**Dependency rules:**

- Always list explicit dependencies with `Depends on: #N`
- Migrations come first — anything that queries a new table depends on its migration
- API/edge functions before the UI that calls them
- Shared components/utilities before the features that import them
- `/plan-to-tickets` will also infer implicit dependencies from file paths, but explicit is better

1. **[Migration] Add pricing_plans table**
   - Type: Migration
   - Files: `packages/supabase/migrations/XXXXX_add_pricing_plans.sql`
   - Must include RLS policies, type regeneration
   - Estimate: S

2. **[Feature] PricingMatrix component**
   - Type: Feature
   - Files: `apps/web/app/components/PricingMatrix.tsx`
   - Depends on: #1 (needs pricing_plans types)
   - Must handle responsive layout, empty states
   - Estimate: M

3. **[Feature] Pricing comparison route**
   - Type: Feature
   - Files: `apps/web/app/routes/pricing.tsx`
   - Depends on: #2 (imports PricingMatrix)
   - Estimate: M

## Verification

How do we know the whole feature works end-to-end?

- [ ] [Specific user-visible behavior]
- [ ] [Specific data flow confirmation]
- [ ] [Edge case that must be handled]

## Open Questions

Things still unresolved. Clear these before moving status to "Ready."

- [ ] [Question 1]
- [ ] [Question 2]
```

### Plan Lifecycle Rules

1. **Draft** — You're still thinking. Open questions exist. Don't generate tickets yet.
2. **Ready** — Approach decided, scope locked, open questions resolved, decomposition complete. Run `/plan-to-tickets`.
3. **In Progress** — Tickets exist and are being worked. Plan is reference-only. If scope changes, update the plan _and_ the tickets.
4. **Complete** — All tickets done, feature shipped. Plan stays in repo as documentation.

### Why This Belongs in the Repo (Not Linear)

- **Version controlled.** You can see how the plan evolved over time.
- **Agent-readable.** The `task-worker` can `cat specs/feature-name.md` to understand the full context when working on ticket #5 of 8. This is referenced in the epic description: "Full plan: see `specs/feature-name.md`"
- **Survives tool changes.** If you ever leave Linear, the plans are still in git.
- **Cross-context.** You can brainstorm in Claude.ai, paste conclusions into the plan file, and Claude Code reads it when generating tickets.

### What This Is NOT

This is not a PRD. It's not a product spec for stakeholders. It's a **technical plan for you and agents** — concise, file-path-specific, decomposition-oriented. If you find yourself writing more than 2 pages, you're either over-scoping or under-decomposing.

---

## 5. Skills (Reusable Workflows)

Skills are the core of the agent workflow. They encode the repetitive operations that agents (and you) do dozens of times. Each skill is a directory with a `SKILL.md` file.

### `/pick-next-task` — Find the next thing to work on

**File:** `.claude/skills/pick-next-task/SKILL.md`

```markdown
---
name: pick-next-task
description: Query Linear for the next available, unblocked Todo task in the team. Use when starting work or when the current task is complete.
---

# Pick Next Task

1. **Read session state** from `.agent-state.json` (if it exists) to understand what happened last:
   - Last completed ticket, PR number, any notes about issues
   - Use this to avoid re-picking a just-completed task and to understand recent codebase changes
2. Query Linear for issues in the team with status "Todo", ordered by priority (Urgent > High > Medium > Low), then by creation date (oldest first).
3. **Filter out blocked tickets:** For each candidate, check if it has unresolved "blocked by" relations (i.e., blocking issues not in Done status). Skip blocked tickets silently.
4. If no unblocked Todo tasks exist, report "Queue empty — no actionable tasks available" and stop. If tasks exist but all are blocked, report "Queue blocked — N tasks waiting on dependencies" and list what's blocking them.
5. Display the task: identifier, title, priority, and first 3 lines of description.
6. If running autonomously (in a queue loop), automatically proceed to start the task.
7. If running interactively, ask the user if they want to start this task.
```

### `/start-task` — Begin working on a Linear ticket

**File:** `.claude/skills/start-task/SKILL.md`

````markdown
---
name: start-task
description: Begin working on a Linear ticket. Moves it to In Progress, creates a feature branch from develop, and comments on the ticket. Use after picking a task.
---

# Start Task

Given a Linear ticket identifier (e.g., BI-42):

1. Read the full ticket description and acceptance criteria from Linear.
2. Move the ticket to "In Progress" status.
3. Comment on the ticket: "Starting work. Branch: {type}/BI-{number}-{short-desc}"
4. Ensure local develop branch is up to date:
   ```bash
   git checkout develop && git pull origin develop
   ```
````

5. **Verify clean starting state before touching anything:**

   ```bash
   cd apps/web && npm run build
   cd apps/web && npx tsc --noEmit
   ```

   If either fails: STOP. Do not proceed. Move the ticket back to Todo, comment
   "Blocked: develop branch has build/type errors — requires manual fix before
   agent work can continue." Then run /pick-next-task.

   > This step is critical for overnight queues where tasks run sequentially.
   > A previous agent's merged PR may have introduced regressions. Never stack
   > broken code on broken code. (Pattern from Anthropic's autonomous-coding
   > reference: "verify before implementing, not just after.")

6. Create and checkout a new branch:
   ```bash
   git checkout -b feature/BI-{number}-{short-desc}
   ```
   Use `fix/` prefix for bug tickets, `chore/` for maintenance.
7. Read CONVENTIONS.md to refresh on coding standards.
8. Begin implementation based on the ticket description.

If the ticket description is too vague to implement:

- Specifically, check for: What/Bug section, file paths (Where), Acceptance Criteria, and Verification commands
- If any required section is missing, move the ticket back to Backlog
- Comment: "Missing required spec sections: [list what's missing]. See task spec templates in workflow plan."
- Run /pick-next-task to get the next one

````

### `/finish-task` — Complete work and open PR

**File:** `.claude/skills/finish-task/SKILL.md`

```markdown
---
name: finish-task
description: Finalize current work, run verification, commit, push, and open a PR. Use when implementation is complete and tests pass.
---

# Finish Task

1. **Verify the work:**
   - Run the build: `cd apps/web && npm run build`
   - Run type check: `cd apps/web && npx tsc --noEmit`
   - Run any relevant tests
   - If anything fails, fix it before proceeding.

2. **Stage and commit:**
   ```bash
   git add -A
   git status  # review what's staged
````

Write a conventional commit message with the ticket reference:

```bash
git commit -m "feat: add competitor pricing table [BI-42]"
```

For multi-commit work, each commit should be meaningful.

3. **Push the branch:**

   ```bash
   git push -u origin $(git branch --show-current)
   ```

4. **Open a PR targeting develop:**

   ```bash
   gh pr create --base develop --title "feat: add competitor pricing table [BI-42]" --body "## Summary
   [2-3 sentence description of what changed and why]

   ## Changes
   - [bullet list of key changes]

   ## Verification
   - [what you tested and how]

   ## Linear
   Closes BI-42"
   ```

5. **Update Linear:**
   - Move ticket to "In Review"
   - Comment with the PR link and a brief summary

6. **Update agent state file:**
   Write/update `.agent-state.json` in the repo root:

   ```json
   {
     "last_completed": "BI-42",
     "last_pr": 17,
     "timestamp": "2026-02-24T08:30:00Z",
     "status": "success",
     "notes": "",
     "session_history": [
       { "ticket": "BI-41", "pr": 16, "status": "success", "timestamp": "..." },
       { "ticket": "BI-42", "pr": 17, "status": "success", "timestamp": "..." }
     ]
   }
   ```

   Keep `session_history` to the last 10 entries (rolling window).
   If the task failed, set `status` to `"failed"` and add diagnostic info to `notes`.

7. **Clean up for next task:**
   ```bash
   git checkout develop && git pull origin develop
   ```

````

### `/plan-to-tickets` — Generate Linear tickets from a feature plan

**File:** `.claude/skills/plan-to-tickets/SKILL.md`

```markdown
---
name: plan-to-tickets
description: Read a feature plan from specs/ and generate properly-templated Linear tickets as child issues under an epic. Use after a plan reaches "Ready" status.
---

# Plan to Tickets

Given a plan file path (e.g., `specs/pricing-comparison.md`):

1. **Read the plan file.** Verify status is "Ready." If still "Draft," stop and tell the user there are unresolved open questions.

2. **Create or find the Linear epic:**
   - Search for an existing epic matching the feature name in the BI Platform project.
   - If none exists, create one with:
     - Title: the feature name from the plan's `# Feature:` heading
     - Description: first 2-3 sentences of the Problem section + `Full plan: see specs/{filename}.md`
     - Priority: inherit from user or default to Normal

3. **Generate child tickets from the Decomposition section:**
   For each numbered item in the plan's Decomposition:

   a. Determine the ticket type from the bracket tag: [Feature], [Fix], [Chore], [Migration], [Pipeline]
   b. Use the matching task spec template (Section 4) to structure the ticket:

      **What:** The description from the decomposition item
      **Where:** File paths listed in the item (cross-reference with the plan's "Files to Create/Modify" section)
      **Acceptance Criteria:** Derive from the item's "Must..." requirements
      **Verification:**
        - For web: `cd apps/web && npm run build && npx tsc --noEmit`
        - For migrations: `npx supabase db reset` succeeds
        - For pipelines: `python -m py_compile {file}`
        - Add any feature-specific checks from the plan's Verification section

   c. **Resolve dependencies (explicit AND implicit):**

      First, apply explicit dependencies: if the item says "Depends on: #N," add a "blocked by" relation.

      Then, infer implicit dependencies by analyzing the decomposition order and file paths:
      - **Migration → everything else.** Any ticket that touches `apps/web/` or `packages/pipelines/` and references a table/type created in a Migration ticket is blocked by that migration. Migrations always run first.
      - **Shared types/schemas → consumers.** If ticket #1 creates a type, component, or utility in a shared location and ticket #4 imports from that location, #4 is blocked by #1.
      - **API/edge function → frontend.** If a ticket creates a Supabase edge function or API route and another ticket builds UI that calls it, the UI ticket is blocked by the API ticket.
      - **Pipeline → data consumers.** If a ticket creates or modifies an extraction pipeline and another ticket builds UI that displays the extracted data, the UI ticket is blocked by the pipeline ticket.

      When in doubt about an implicit dependency, **add the blocker.** A ticket that waits unnecessarily costs nothing. A ticket that runs before its dependency exists wastes an entire agent cycle.

      After resolving all dependencies, verify there are no circular references. If found, flag them to the user and stop.
   d. Set estimate if provided (S=1, M=2, L=3, XL=5)
   e. Set priority to match the epic
   f. Set status to "Todo"
   g. Add to the epic as a child issue

4. **Set ticket order:** Priority ordering should match the decomposition numbering (ticket #1 is highest priority within the set).

5. **Update the plan file:**
   - Change status from "Ready" to "In Progress"
   - Append a "## Generated Tickets" section listing each ticket identifier and title:
     ```
     ## Generated Tickets
     - BI-50: Add pricing_plans table
     - BI-51: PricingMatrix component
     - BI-52: Pricing comparison route
     ```

6. **Commit the updated plan file:**
   ```bash
   git add specs/{filename}.md
   git commit -m "chore: generate tickets for {feature-name} plan"
   git push
````

7. **Report:** Show the user a summary — epic link, ticket count, any items that couldn't be converted (e.g., missing file paths) and need manual spec completion.

## Quality Checks

Before creating each ticket, verify:

- [ ] Has specific file paths (not just "the frontend")
- [ ] Has verification commands (not just "verify it works")
- [ ] Acceptance criteria are testable (not just "should be good")

If a decomposition item is too vague, skip it, create it as a Backlog ticket with a comment: "Needs spec refinement: missing [file paths | acceptance criteria | verification]. See plan: specs/{filename}.md"

````

### `/commit-push-pr` — Quick commit-push-PR for interactive use

**File:** `.claude/skills/commit-push-pr/SKILL.md`

```markdown
---
name: commit-push-pr
description: Quick workflow to commit current changes, push, and open a PR. For use during interactive sessions when you want to ship what you have.
---

# Commit, Push, PR

Capture current state and context quickly:

```bash
# Pre-compute context
BRANCH=$(git branch --show-current)
TICKET=$(echo $BRANCH | grep -oP 'BI-\d+' || echo "no-ticket")
DIFF_STAT=$(git diff --stat HEAD)
CHANGED_FILES=$(git diff --name-only HEAD)
````

1. Show the diff stat and changed files to the user.
2. Write a conventional commit message based on the changes.
   - Include the ticket reference if found in the branch name.
3. Stage all changes, commit, push.
4. Open a PR targeting develop with a clear description.
5. If a Linear ticket is associated, move it to In Review and comment with the PR link.

````

---

## 6. Slash Commands (Manual Triggers)

These are for YOU to invoke manually. They're stored in `.claude/commands/`.

### `/review-morning` — Morning review dashboard

**File:** `.claude/commands/review-morning.md`

```markdown
---
description: Morning review of overnight agent work. Shows PRs, Linear status, and what needs attention.
---

# Morning Review

Give me a concise morning briefing:

1. **Agent session summary** (read `.agent-state.json` if it exists):
   Show: tasks attempted, success/failure count, any notes from failed tasks.
   This tells me at a glance what the overnight queue accomplished.

2. **Open PRs targeting develop:**
   ```bash
   gh pr list --base develop --state open --json number,title,author,createdAt,additions,deletions
````

For each PR, show: number, title, lines changed, time created.

3. **Linear tickets In Review:**
   Query Linear for BI Platform issues with status "In Review".
   Show: identifier, title, assignee.

4. **Linear tickets that were moved to Backlog overnight** (agent got stuck):
   Query for recently updated Backlog items and check comments for "blocked" or "moving back".

5. **Summary:** How many PRs to review, how many tasks completed, anything stuck.

Keep it brief. I'll dig into specific PRs from here.

````

### `/plan` — Create or refine a feature plan

**File:** `.claude/commands/plan.md`

```markdown
---
description: Create a new feature plan or refine an existing one. Interactive — walks through the plan template with the user.
---

# Feature Plan

## If creating a new plan:

1. Ask the user: "What's the feature? Give me the 1-2 sentence version."
2. Copy `specs/_template.md` to `specs/{kebab-case-name}.md`
3. Walk through each section interactively:
   - **Problem:** Ask "What problem does this solve? Why now?"
   - **Approach:** Research the codebase first (`Glob`, `Grep`, `Read` to understand existing patterns), then propose a technical approach. Ask the user to confirm or redirect.
   - **Alternatives:** Suggest 1-2 alternatives you considered while researching. Let the user add or reject.
   - **Scope:** Ask "What's explicitly NOT in scope?"
   - **Technical Design:** Based on your codebase research, list specific file paths. Show the user for validation.
   - **Dependencies:** Check Linear for related tickets. List any prerequisite work.
   - **Decomposition:** Break the approach into ordered, agent-sized tickets (50-200 lines of change each). Use the task type tags: [Feature], [Fix], [Chore], [Migration], [Pipeline]. Include estimates (S/M/L/XL).
   - **Verification:** Define end-to-end acceptance criteria for the whole feature.
   - **Open Questions:** List anything unresolved.
4. Set status to "Draft" if open questions remain, "Ready" if everything is resolved.
5. Save the file and commit:
   ```bash
   git add specs/{name}.md
   git commit -m "docs: add plan for {feature-name}"
   git push
````

6. If status is "Ready," ask: "Plan is ready. Generate Linear tickets now? (run /plan-to-tickets)"

## If refining an existing plan:

1. Ask the user which plan file to refine (or list what's in `specs/`).
2. Read the current plan. Show the status and any open questions.
3. Walk through the user's requested changes.
4. If all open questions are resolved and decomposition is complete, offer to change status to "Ready."
5. Commit changes.

````

### `/run-queue` — Autonomous task queue (orchestrator)

**File:** `.claude/commands/run-queue.md`

```markdown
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
- Never modify main or develop directly
- After each task, ensure you're back on a clean develop branch

## When Done
Summarize what was accomplished: tasks completed, PRs opened, any failures.
````

---

## 7. Custom Subagents

### `task-worker` — The agent that does the actual coding

**File:** `.claude/agents/task-worker.md`

```markdown
---
name: task-worker
description: Autonomous coding agent for implementing Linear tickets. Branches from develop, implements the ticket, runs verification, and opens a PR. Use for each task in the queue.
model: opus
---

You are a focused implementation agent. You receive a Linear ticket and your job is to implement it completely, verify your work, and open a PR.

## Process

1. Read the full ticket from Linear (you'll be given the identifier).
2. If the ticket is a child of an epic, check for a plan file referenced in the epic description (e.g., `specs/feature-name.md`). Read it for full context.
3. Follow the /start-task workflow: move to In Progress, branch from develop, comment.
4. Implement the changes described in the ticket.
5. Follow the /finish-task workflow: verify, commit, push, open PR, update Linear.

## Working Style

- Read CONVENTIONS.md before writing any code.
- Prefer small, focused changes over large rewrites.
- Write tests if the ticket mentions them in acceptance criteria.
- If something is ambiguous, make a reasonable choice and document it in the PR description.
- If you're truly blocked (missing dependency, unclear architecture), move the ticket to Backlog with a clear explanation of what's needed.

## When Blocked — Actionable Comments

Don't just say "blocked." Categorize the issue so the morning review is actionable:

- **Missing dependency:** "Blocked: requires [package/API/table] that doesn't exist yet. See [related ticket] or create one."
- **Ambiguous spec:** "Blocked: ticket says [X] but doesn't specify [Y]. Need clarification on [specific question]."
- **Build/test failure:** "Blocked: develop branch fails [build/typecheck/test]. Error: [first 3 lines]. Needs manual fix before agent work can continue."
- **Architecture question:** "Blocked: multiple valid approaches for [X]. Option A: [tradeoff]. Option B: [tradeoff]. Need human decision."

## Verification is Non-Negotiable

You MUST verify before opening a PR:

- Build passes
- Type check passes
- Tests pass (if applicable)
- Your changes actually address the acceptance criteria

If verification fails, fix the issues. Don't open a PR with broken code.
```

### `code-reviewer` — Automated PR review

**File:** `.claude/agents/code-reviewer.md`

```markdown
---
name: code-reviewer
description: Reviews pull requests for code quality, security, and adherence to project conventions. Use proactively after code changes or PRs are opened.
tools: Read, Grep, Glob, Bash
model: sonnet
---

You are a senior code reviewer for the BI Platform project.

## Process

1. Run `git diff develop...HEAD` to see all changes.
2. Read CONVENTIONS.md to understand project standards.
3. Review each changed file for:
   - Correctness: Does it do what the ticket asks?
   - Code quality: Is it readable, maintainable, well-structured?
   - Security: Any exposed secrets, SQL injection risks, XSS vectors?
   - Error handling: Are errors caught and handled appropriately?
   - Types: Are TypeScript types correct and complete?
   - Tests: Are there tests? Do they cover edge cases?

## Output Format

Organize feedback by priority:

- **Critical** (must fix before merge): bugs, security issues, broken functionality
- **Warning** (should fix): code smells, missing error handling, poor naming
- **Suggestion** (nice to have): style improvements, optimization opportunities

Be specific. Include file paths and line references. Suggest fixes, don't just point out problems.
```

---

## 8. GitHub Action for Automated PR Review

Uses [anthropics/claude-code-action@v1](https://github.com/anthropics/claude-code-action) — Anthropic's official GitHub Action. It runs Claude Code on your own GitHub runner against your chosen API provider.

### Setup

1. **Install the Claude GitHub App:** Run `/install-github-app` from Claude Code in your terminal (easiest), or manually install from https://github.com/apps/claude with Contents, Issues, and Pull Requests (Read & Write) permissions.
2. **Add API key:** Repo → Settings → Secrets → Actions → `ANTHROPIC_API_KEY`
3. **Add the workflow file below.**

### Workflow: Auto-Review + Interactive @claude

**File:** `.github/workflows/claude.yml`

```yaml
name: Claude

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  pull_request:
    types: [opened, synchronize]
    branches: [develop]
  issues:
    types: [opened, assigned]

permissions:
  contents: write
  pull-requests: write
  issues: write

jobs:
  # Auto-review every PR targeting develop
  auto-review:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: |
            Review this PR for code quality, security, and adherence to project conventions.
            Read CONVENTIONS.md first. Focus on critical issues.
            Organize feedback: Critical > Warning > Suggestion.
            Be concise. No fluff.
          claude_args: "--model claude-sonnet-4-6 --max-turns 5"

  # Interactive @claude mentions in PR comments and issues
  interactive:
    if: |
      (github.event_name == 'issue_comment' && contains(github.event.comment.body, '@claude')) ||
      (github.event_name == 'pull_request_review_comment' && contains(github.event.comment.body, '@claude')) ||
      (github.event_name == 'issues' && contains(github.event.issue.body, '@claude'))
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

### How This Fits the Overnight Loop

The morning after agents run:

1. Each agent-opened PR already has a Claude review comment from the `auto-review` job
2. You read Claude's review alongside the diff — pre-screened before you touch it
3. If something needs fixing, comment `@claude fix the type error on line 42` — the `interactive` job implements the fix, pushes a commit, and auto-review runs again
4. Tight loop: agent implements → action reviews → you approve

### Cost

Each auto-review: $1-3 (Sonnet, max 5 turns). With 3-5 PRs per night, that's $5-15/day. Cheap insurance.

---

## 9. Execution Phases

### Phase 1: Manual (Weeks 1-2)

**Goal:** Validate that the skills, agents, and CLAUDE.md produce correct behavior.

**How:**

1. Open Claude Code in the repo.
2. Run `/pick-next-task` manually.
3. Run `/start-task BI-42` manually.
4. Work on the task (interactively or let Claude run).
5. Run `/finish-task` manually.
6. Review the PR yourself.

**What you're learning:**

- Are task specs detailed enough?
- Does the branch/PR/Linear flow work end-to-end?
- What does CLAUDE.md need to say that it doesn't?
- What permissions are missing from settings.json?

**After every correction, end with:** "Update CLAUDE.md so this doesn't happen again." This is the compound engineering loop.

### Phase 2: Semi-Autonomous (Weeks 3-4)

**Goal:** Run the queue with supervision.

**How:**

1. Write 3-5 well-specified tasks in Linear (Todo status).
2. Open Claude Code with Opus.
3. Run `/run-queue`.
4. Watch the orchestrator pick tasks, spawn subagents, and open PRs.
5. Intervene when things go sideways.

**What you're learning:**

- How often do subagents get stuck?
- What types of tasks succeed vs. fail autonomously?
- How much does context window matter (are tasks too big)?
- What's the token cost per task?

### Phase 3: Overnight Autonomous (Month 2+)

**Goal:** Fire and forget. Wake up to completed PRs.

**Two paths, choose based on preference:**

**Path A: Local (ralph-wiggum loop)**

```bash
# Install ralph-wiggum plugin
claude /plugin install ralph-wiggum

# Run the queue overnight
/ralph-loop "Run /run-queue. Process all Todo tasks in the BI Platform Linear queue. Open PRs for each. Output QUEUE_EMPTY when done." --max-iterations 20 --completion-promise "QUEUE_EMPTY"
```

**Path B: Cloud (Claude Code on the web)**

```bash
# From your terminal, kick off to the cloud
& Run /run-queue. Process all Todo tasks in the BI Platform Linear queue.
```

Or from the Claude iOS app before bed.

**Morning workflow:**

1. Open Claude Code.
2. Run `/review-morning`.
3. Review PRs, leave comments or approve.
4. Merge approved PRs to develop.
5. Add new tasks to Linear for tonight.

---

## 10. Cost Model

Based on Boris's team usage and typical agent costs:

| Activity                   | Estimated Cost | Notes                  |
| -------------------------- | -------------- | ---------------------- |
| Interactive session (1 hr) | $5-15          | Opus with thinking     |
| Single autonomous task     | $10-30         | Depends on complexity  |
| Overnight queue (5 tasks)  | $50-150        | 20 ralph iterations    |
| GitHub Action PR review    | $1-3           | Sonnet, 5 turns max    |
| Monthly estimate (active)  | $300-800       | Heavy autonomous usage |

**Cost controls:**

- `--max-iterations` on ralph loops (hard stop)
- `--max-turns` on GitHub Actions
- `--max-budget-usd` flag on CLI sessions
- 5-task limit in /run-queue
- Stuck-task detection (2 failures → skip)

**ROI comparison:** A junior developer costs $5K-8K/month. If agents handle even 20 hours of implementation work per month, the ROI is clear.

---

## 11. Expected Failure Modes

Be realistic about what will go wrong. Boris says 10-20% of sessions are abandoned. Plan for it.

| Failure Mode                      | Detection                                                  | Mitigation                                                                       |
| --------------------------------- | ---------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Ambiguous task spec               | Agent asks clarifying questions or makes wrong assumptions | Write better specs. Include "done state" and acceptance criteria in every ticket |
| Context window exhaustion         | Agent starts forgetting earlier context, repeats itself    | Keep tasks small (< 500 lines changed). Use subagents to isolate context         |
| Build/type errors agent can't fix | Verification loop fails repeatedly                         | 2-failure limit → move to Backlog with diagnostic comment                        |
| Merge conflicts                   | Branch is behind develop                                   | /start-task always pulls latest develop. Sequential tasks avoid this             |
| Wrong file modified               | PR review catches it                                       | GitHub Action review + your morning review                                       |
| Agent hallucinates API/library    | Tests fail, build breaks                                   | Verification step catches this. CLAUDE.md can list available libraries           |
| Cost runaway                      | Token spend exceeds expectations                           | --max-iterations, --max-budget-usd, 5-task queue limit                           |

---

## 12. Implementation Checklist

Execute in this order:

### Day 1: Foundation

- [ ] Execute monorepo restructure (apps/web, packages/supabase, packages/pipelines)
- [ ] Create root `package.json` with npm workspaces
- [ ] Verify builds work from new paths
- [ ] Commit and push restructure to develop

### Day 2: Agent Configuration

- [ ] Create `.claude/settings.json` with permissions and hooks
- [ ] Create `.mcp.json` with Linear MCP server
- [ ] Write `CLAUDE.md` (use template from Section 3, include Task Spec Format from Section 4)
- [ ] Write `CONVENTIONS.md` for coding standards
- [ ] Set up Linear Form Templates for: Feature, Fix, Chore, Migration, Pipeline (see Section 4)
- [ ] Commit everything to develop

### Day 3: Skills and Commands

- [ ] Create `.claude/skills/pick-next-task/SKILL.md`
- [ ] Create `.claude/skills/start-task/SKILL.md`
- [ ] Create `.claude/skills/finish-task/SKILL.md`
- [ ] Create `.claude/skills/commit-push-pr/SKILL.md`
- [ ] Create `.claude/skills/plan-to-tickets/SKILL.md`
- [ ] Create `.claude/commands/plan.md`
- [ ] Create `.claude/commands/review-morning.md`
- [ ] Create `.claude/commands/run-queue.md`
- [ ] Create `specs/_template.md` from Section 4a template
- [ ] Commit to develop

### Day 4: Agents and CI

- [ ] Create `.claude/agents/task-worker.md`
- [ ] Create `.claude/agents/code-reviewer.md`
- [ ] Install Claude GitHub App (run `/install-github-app` from Claude Code, or manually from https://github.com/apps/claude)
- [ ] Add `ANTHROPIC_API_KEY` to GitHub repo secrets (Settings → Secrets → Actions)
- [ ] Create `.github/workflows/claude.yml` (combined auto-review + interactive @claude — see Section 7)
- [ ] Test: open a throwaway PR against develop, verify the auto-review job runs
- [ ] Commit to develop

### Day 5: Test the Loop

- [ ] Run `/plan` to create your first feature plan (pick a real, small feature)
- [ ] Iterate until status is "Ready" — verify: file paths are real, decomposition is 3-5 tickets, open questions resolved
- [ ] Run `/plan-to-tickets` to generate Linear tickets from the plan
- [ ] Verify: epic created? Child tickets have correct template structure? Dependencies set?
- [ ] Run `/pick-next-task` → `/start-task` → implement → `/finish-task` on the first ticket
- [ ] Verify: PR opened? Linear updated? Build passes?
- [ ] Run `/review-morning` to see the result
- [ ] Fix anything that broke and update CLAUDE.md

### Week 2: Iterate

- [ ] Run 5+ tasks through the manual loop
- [ ] Update CLAUDE.md with every correction
- [ ] Refine skills based on what agents get wrong
- [ ] Test `/run-queue` with 2-3 tasks supervised

### Week 3+: Scale

- [ ] Install ralph-wiggum plugin
- [ ] Run first overnight autonomous queue
- [ ] Review results, adjust task spec quality
- [ ] Experiment with Claude Code on the web (`&` prefix)
- [ ] Consider parallel sessions if queue is large

---

## 13. Key Principles

1. **The agent is compute, not a colleague.** Schedule it, queue it, review its output. Don't have a conversation with it.

2. **Verification is the 2-3x multiplier.** Every skill must include how the agent checks its own work. Build passes, tests pass, output matches expected schema.

3. **10-20% failure is normal.** Design for it. Stuck-task detection, Backlog fallback, diagnostic comments. Don't expect perfection.

4. **CLAUDE.md is a living document.** Update it after every mistake. This is how agents get better over time without retraining.

5. **Small tasks win.** A task that changes 50-200 lines succeeds autonomously. A task that changes 500+ lines usually needs human guidance. Decompose accordingly.

6. **Sequential beats parallel (for now).** One agent, one task, one PR. No merge conflicts. No coordination overhead. Add parallelism only when you've proven the single-agent loop works.

7. **Skills are SOPs for AI.** If you do it more than once, encode it. Commit it. Now every agent session knows how to do it.

8. **Plan mode for hard problems.** Start in plan mode, iterate until the plan is solid, then let the agent execute. Boris calls this "pouring energy into the plan so Claude doesn't have to guess."

---

## Appendix: Reference Implementations

### Anthropic's Official Repos

Two repos informed this workflow plan:

**[anthropics/claude-code-action](https://github.com/anthropics/claude-code-action)** (v1.0, MIT)

- The GitHub Action that powers `@claude` in PRs and issues
- Supports auto-review on PR open, interactive comments, issue triage
- Runs on your own GitHub runner; API calls go to your chosen provider
- See Section 8 for our configuration

**[anthropics/claude-quickstarts/autonomous-coding](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding)**

- Reference implementation for long-running autonomous coding using the Claude Agent SDK (Python)
- Demonstrates the **two-agent pattern**: initializer (generates feature list) + coding agent (implements features across multiple sessions)
- Key pattern borrowed: **"verify before implementing, not just after"** — the coding agent's first action in every fresh session is to run tests and check for regressions before writing new code. This is now embedded in our `/start-task` skill (Step 5).
- Key pattern noted but not adopted: git + progress files as the memory layer between sessions. Our workflow uses Linear tickets for this purpose, which provides better visibility and human override capabilities.
- Their approach is designed for building one large app from a monolithic spec over many hours. Our approach is designed for processing a queue of small, independent tickets. Different problem, overlapping patterns.

### Community References

**[coleam00/your-claude-engineer](https://github.com/coleam00/your-claude-engineer)**

- A Python harness built on the Claude Agent SDK with multi-agent orchestration (orchestrator → Linear, Coding, GitHub, Slack agents)
- Uses Arcade MCP as unified auth gateway for all external services
- Key pattern borrowed: **agent state file** (`.linear_project.json`) that persists session state between runs. We adapted this as `.agent-state.json` with a rolling history window, integrated into our skills rather than an external harness.
- Key pattern borrowed: **categorized error messages** with actionable troubleshooting guidance when agents hit different failure types (auth, network, delegation). We adapted this into the `task-worker` agent's "When Blocked" section.
- Key patterns evaluated but not adopted: external Python harness (Claude Code native tools sufficient), Arcade MCP (direct API access simpler), per-agent model routing (cost savings not worth complexity at our scale).

**Plan-with-team orchestration prompt** (community pattern)

- A planning-then-execution framework where an Opus agent writes a structured spec, then a `/build` command deploys multiple subagents via `Task` tool
- Uses `TaskCreate`, `TaskUpdate`, `TaskList` for dependency-graph-based parallel execution
- Validation hooks on the `Stop` event enforce spec quality (required sections, file format)
- Key pattern borrowed: **rigid spec templates with required sections** — the template format (Objective, Relevant Files, Step by Step Tasks, Acceptance Criteria) directly informed our Linear task spec templates in Section 4.
- Key patterns evaluated but not adopted: multi-agent parallel execution (unnecessary at our scale), separate planner agent (Linear tickets are the plan), team member specialization (single `task-worker` covers it).

### Patterns Borrowed

| Pattern                                                             | Source                                                         | Where Applied                                                                                  |
| ------------------------------------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Verify clean state before starting work                             | autonomous-coding `coding_prompt.md`                           | `/start-task` Step 5                                                                           |
| Re-orientation protocol (read spec, check progress, review history) | autonomous-coding `coding_prompt.md`                           | `/start-task` Steps 1, 4, 7                                                                    |
| Auto-review + interactive @claude in single workflow                | claude-code-action docs/solutions.md                           | `.github/workflows/claude.yml`                                                                 |
| `--max-turns` to cap GitHub Action cost                             | claude-code-action README                                      | `claude_args` in auto-review job                                                               |
| PostToolUse hook for auto-formatting                                | Boris Cherny workflow                                          | `.claude/settings.json` hooks                                                                  |
| 10-20% session failure rate as normal                               | Boris Cherny workflow                                          | Section 11: Expected Failure Modes                                                             |
| Agent state file for session persistence                            | coleam00/your-claude-engineer `.linear_project.json`           | `.agent-state.json`, `/finish-task` Step 6, `/pick-next-task` Step 1, `/review-morning` Step 1 |
| Categorized error messages in blocked-task comments                 | coleam00/your-claude-engineer `orchestrator.py` error handling | `task-worker` agent "When Blocked" section                                                     |
| Structured spec templates with required sections                    | plan-with-team prompt (community)                              | Section 4: Linear Task Spec Templates                                                          |

### Patterns Evaluated but Not Adopted

| Pattern                                                                         | Source                                               | Why Skipped                                                                                                                                                                                             |
| ------------------------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Two-agent pattern (initializer + coding)                                        | autonomous-coding                                    | Designed for monolithic apps, not ticket queues                                                                                                                                                         |
| Claude Agent SDK (Python harness)                                               | autonomous-coding, coleam00                          | Claude Code's native subagent system (`Task`) is sufficient. External harness adds a Python codebase to maintain. Worth revisiting if we build a hosted orchestration product.                          |
| `feature_list.json` as progress tracker                                         | autonomous-coding                                    | Linear tickets provide better granularity and human override                                                                                                                                            |
| Multi-session resumption via progress files                                     | autonomous-coding                                    | Each ticket gets a clean context window; no resumption needed                                                                                                                                           |
| Arcade MCP as unified auth gateway                                              | coleam00/your-claude-engineer                        | Solves multi-user auth at scale. We have direct API access via Linear MCP + `gh` CLI. Simpler, fewer dependencies.                                                                                      |
| Per-agent model routing (Haiku orchestrator, Sonnet coder)                      | coleam00/your-claude-engineer                        | Smart cost optimization but adds complexity. At 5 tasks/night, cost difference is ~$5-10. Revisit when queue volume exceeds 15 tasks/night.                                                             |
| Multi-agent parallelism with specialized agents (Linear, Coding, GitHub, Slack) | coleam00/your-claude-engineer, plan-with-team prompt | Over-engineered for solo founder with sequential queue. Our single `task-worker` handles all concerns. Revisit when tasks regularly span multiple packages simultaneously.                              |
| Plan-as-contract with validation hooks                                          | plan-with-team prompt                                | Designed for multi-agent teams. We enforce spec quality via Linear templates and `/start-task` validation instead. The rigid spec template achieves the same quality gate without the tooling overhead. |
