# Agentic Development Workflow Template

A GitHub template repository that provides a complete AI-agent-driven development workflow using **Claude Code** and **Linear**. Clone it, replace the placeholders, and you have a fully functional system for autonomous task execution — skills, agents, commands, CI, and documentation.

## Philosophy

**The prompt is the product.** `CLAUDE.md` and task specs are where intelligence lives. Scripts are disposable. Conventions are version-controlled and iterable. Every time an agent makes a mistake, you update a file — that fix persists for every future session. This is compound engineering: mistakes become institutional memory.

## Quick Start

1. **Use this template** — Click "Use this template" on GitHub to create your repository.

2. **Replace placeholders** — Find and replace these values across all files:

   | Placeholder               | Description           | Example                         |
   | ------------------------- | --------------------- | ------------------------------- |
   | `{{PROJECT_NAME}}`        | Your project name     | `BI Platform`                   |
   | `{{PROJECT_DESCRIPTION}}` | One-line description  | `Competitive Intelligence SaaS` |
   | `{{TEAM_NAME}}`           | Your Linear team name | `BI Platform`                   |
   | `{{BRANCH_PREFIX}}`       | Ticket/branch prefix  | `BI`                            |
   | `{{MAIN_BRANCH}}`         | Production branch     | `main`                          |
   | `{{DEVELOP_BRANCH}}`      | Integration branch    | `develop`                       |

   ```bash
   # Example: replace all placeholders at once
   find . -type f -not -path './.git/*' -not -path './node_modules/*' \
     -exec sed -i '' \
       -e 's/{{PROJECT_NAME}}/BI Platform/g' \
       -e 's/{{PROJECT_DESCRIPTION}}/Competitive Intelligence SaaS/g' \
       -e 's/{{TEAM_NAME}}/BI Platform/g' \
       -e 's/{{BRANCH_PREFIX}}/BI/g' \
       -e 's/{{MAIN_BRANCH}}/main/g' \
       -e 's/{{DEVELOP_BRANCH}}/develop/g' \
       {} +
   ```

3. **Set up Linear** — Create a team in Linear matching your `{{TEAM_NAME}}`. Create issue templates for Feature, Fix, Chore, Migration, and Pipeline ticket types (see Task Spec Format in `CLAUDE.md`).

4. **Install Claude GitHub App** — Run `/install-github-app` from Claude Code, or install manually from https://github.com/apps/claude.

5. **Add API key** — Go to your repo Settings → Secrets → Actions → add `ANTHROPIC_API_KEY`.

6. **Customize** — Fill in `CLAUDE.md` with your project-specific architecture, commands, and patterns. Fill in `CONVENTIONS.md` with your coding standards. Update verification commands in skills to match your build tooling.

7. **Install dependencies** — `npm install` from the repo root.

## Repository Structure

```
├── CLAUDE.md                           # Agent brain — project context and rules
├── CONVENTIONS.md                      # Universal standards (git, security)
├── package.json                        # npm workspaces root
├── .mcp.json                           # Linear MCP server config
├── .gitignore                          # Includes agent-specific entries
├── agentic-dev-workflow-plan.md        # The spec/blueprint (reference, optional)
│
├── .claude/
│   ├── settings.json                   # Permissions and hooks
│   ├── skills/
│   │   ├── pick-next-task/SKILL.md     # Find next unblocked Todo task
│   │   ├── start-task/SKILL.md         # Begin work on a Linear ticket
│   │   ├── finish-task/SKILL.md        # Verify, commit, push, open PR
│   │   ├── plan-to-tickets/SKILL.md    # Convert feature plan to Linear tickets
│   │   └── commit-push-pr/SKILL.md     # Quick commit-push-PR for interactive use
│   ├── commands/
│   │   ├── review-morning.md           # Morning review dashboard
│   │   ├── plan.md                     # Interactive feature planning
│   │   └── run-queue.md                # Autonomous task queue orchestrator
│   └── agents/
│       ├── task-worker.md              # Implementation agent (Opus)
│       └── code-reviewer.md            # PR review agent (Sonnet)
│
├── .github/workflows/
│   └── claude.yml                      # Auto-review + interactive @claude
│
├── specs/
│   └── _template.md                    # Feature plan template
│
├── apps/web/                           # Frontend app (README has inlined conventions)
├── packages/
│   ├── supabase/                       # Database & backend (README has inlined conventions)
│   └── pipelines/                      # Data pipelines (README has inlined conventions)
│
└── docs/
    ├── README.md                       # Documentation index
    ├── conventions/                    # Convention library (source-of-truth standards)
    │   ├── typescript.md               # TypeScript conventions
    │   ├── react.md                    # React & component conventions
    │   ├── css-tailwind.md             # CSS & Tailwind conventions
    │   ├── supabase.md                 # Supabase & database conventions
    │   ├── python.md                   # Python conventions
    │   ├── testing-vitest.md           # Vitest unit/integration testing conventions
    │   ├── testing-playwright.md       # Playwright E2E testing conventions
    │   ├── git.md                      # Git workflow conventions
    │   └── security.md                 # Security conventions
    ├── example-claude-md.md            # Reference: fully fleshed-out CLAUDE.md
    ├── example-conventions.md          # Reference: complete coding conventions
    └── example-workflow-instructions.md # Reference: workflow instructions
```

## How It Works

### Skills (Automated Workflows)

Skills are reusable workflows invoked with `/skill-name`:

| Skill              | Purpose                                                                                        |
| ------------------ | ---------------------------------------------------------------------------------------------- |
| `/pick-next-task`  | Queries Linear for the highest-priority unblocked Todo task                                    |
| `/start-task`      | Moves ticket to In Progress, branches from integration branch, verifies clean state            |
| `/finish-task`     | Runs verification, commits, pushes, opens PR, updates Linear                                   |
| `/plan-to-tickets` | Converts a `specs/` plan file into properly-templated Linear tickets with dependency inference |
| `/commit-push-pr`  | Quick commit-push-PR for interactive sessions                                                  |

### Commands (Manual Triggers)

Commands are slash commands you invoke manually:

| Command           | Purpose                                                        |
| ----------------- | -------------------------------------------------------------- |
| `/review-morning` | Morning briefing: PRs, Linear status, overnight agent results  |
| `/plan`           | Interactive feature planning — walks through the plan template |
| `/run-queue`      | Autonomous loop: pick task → implement → PR → repeat (max 5)   |

### Agents (Specialized Subagents)

| Agent           | Model  | Purpose                                        |
| --------------- | ------ | ---------------------------------------------- |
| `task-worker`   | Opus   | Implements a Linear ticket end-to-end          |
| `code-reviewer` | Sonnet | Reviews PRs for quality, security, conventions |

### GitHub Action

The `.github/workflows/claude.yml` provides:

- **Auto-review** — Every PR targeting the integration branch gets a Claude code review
- **Interactive @claude** — Mention `@claude` in any PR comment or issue to get help

## Workflow Phases

### Phase 1: Manual (Weeks 1-2)

Run skills interactively to validate behavior:

```
/pick-next-task → /start-task → implement → /finish-task → review PR
```

After every correction: "Update CLAUDE.md so this doesn't happen again."

### Phase 2: Semi-Autonomous (Weeks 3-4)

Queue 3-5 tasks in Linear, run `/run-queue`, and watch. Intervene when things go sideways. Learn what succeeds autonomously vs. what needs guidance.

### Phase 3: Overnight Autonomous (Month 2+)

Fire and forget. Queue tasks before bed, wake up to PRs:

```
/run-queue → sleep → /review-morning → review PRs → merge → add new tasks
```

## Customization Guide

### Permissions (`.claude/settings.json`)

The default permissions are conservative — universal safe commands only. Add project-specific ones:

```json
{
  "permissions": {
    "allow": ["Bash(npx supabase *)", "Bash(python *)", "Bash(modal *)"]
  }
}
```

### Verification Commands

Skills use generic comments like `<!-- Replace with your project's build/check commands -->`. Fill these in with your actual commands:

- `start-task` Step 5: pre-implementation build verification
- `finish-task` Step 1: post-implementation verification
- `plan-to-tickets` Step 3b: per-package verification

### Adding Skills

Create a new directory in `.claude/skills/` with a `SKILL.md` file:

```
.claude/skills/my-skill/SKILL.md
```

Include YAML frontmatter with `name` and `description`.

### Adding Commands

Create a new `.md` file in `.claude/commands/`:

```
.claude/commands/my-command.md
```

Include YAML frontmatter with `description`.

## Prerequisites

- **Claude Code CLI** — [Install guide](https://docs.anthropic.com/en/docs/claude-code)
- **Linear account** — With a team configured
- **GitHub** — Repository with Claude GitHub App installed
- **`gh` CLI** — [GitHub CLI](https://cli.github.com/) for PR operations
- **Node.js** — For npm workspaces and build tools

## Cost Expectations

| Activity                   | Estimated Cost | Notes                  |
| -------------------------- | -------------- | ---------------------- |
| Interactive session (1 hr) | $5-15          | Opus with thinking     |
| Single autonomous task     | $10-30         | Depends on complexity  |
| Overnight queue (5 tasks)  | $50-150        | Full autonomous loop   |
| GitHub Action PR review    | $1-3           | Sonnet, 5 turns max    |
| Monthly estimate (active)  | $300-800       | Heavy autonomous usage |

**Cost controls:**

- `--max-turns` on GitHub Actions (set in `claude.yml`)
- 5-task limit in `/run-queue`
- Stuck-task detection (2 failures → skip to next)

**ROI comparison:** A junior developer costs $5K-8K/month. If agents handle even 20 hours of implementation work per month, the ROI is clear.

## Documentation

### Convention Library (`docs/conventions/`)

Reusable coding standards organized by technology. These are the source-of-truth files that get inlined into module READMEs:

- `typescript.md` — TypeScript patterns, naming, error handling
- `react.md` — React components, hooks, state management
- `css-tailwind.md` — CSS and Tailwind utility conventions
- `supabase.md` — Supabase client usage, database patterns, SQL migrations
- `python.md` — Python style, typing, project structure
- `testing-vitest.md` — Vitest unit/integration testing, TDD workflow
- `testing-playwright.md` — Playwright E2E testing, page objects, selectors
- `git.md` — Git workflow and commit conventions
- `security.md` — Security rules across all modules

When customizing the template, edit these files to match your standards, then inline the relevant ones into each module's README.

### Reference Examples

The `docs/` directory also contains fully fleshed-out examples from a real project:

- `docs/example-claude-md.md` — What a complete CLAUDE.md looks like
- `docs/example-conventions.md` — What complete coding conventions look like
- `docs/example-workflow-instructions.md` — The workflow instructions that informed the skills

Use these as inspiration when customizing your template files.

## Key Principles

1. **The agent is compute, not a colleague.** Schedule it, queue it, review its output.
2. **Verification is the 2-3x multiplier.** Every skill includes self-checking.
3. **10-20% failure is normal.** Design for it with stuck-task detection and Backlog fallback.
4. **CLAUDE.md is a living document.** Update it after every mistake.
5. **Small tasks win.** 50-200 lines succeeds autonomously. 500+ usually needs guidance.
6. **Sequential beats parallel (for now).** One agent, one task, one PR. No merge conflicts.
7. **Skills are SOPs for AI.** If you do it more than once, encode it. Commit it.
