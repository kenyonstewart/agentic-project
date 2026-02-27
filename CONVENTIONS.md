# Coding Conventions

> **Language and framework conventions live in each module's README.**
> This file covers only universal conventions that apply across all modules.
> See `docs/conventions/` for the full convention library.

## Git & GitHub

### Branching

| Branch               | Purpose                                         |
| -------------------- | ----------------------------------------------- |
| `{{MAIN_BRANCH}}`    | Production. Protected. Deploy target.           |
| `{{DEVELOP_BRANCH}}` | Integration branch. PRs merge here first.       |
| `feature/<name>`     | New features. Branch from `{{DEVELOP_BRANCH}}`. |
| `fix/<name>`         | Bug fixes. Branch from `{{DEVELOP_BRANCH}}`.    |
| `chore/<name>`       | Tooling, deps, config changes.                  |

### Commits

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>: <description>

[optional body]
```

Types:

- `feat` — new feature or capability
- `fix` — bug fix
- `chore` — tooling, deps, config (no user-facing change)
- `refactor` — code restructuring (no behavior change)
- `docs` — documentation only
- `test` — adding or updating tests
- `style` — formatting (no logic change)

Rules:

- Use present tense, imperative mood: "add feature" not "added feature".
- Keep the first line under 72 characters.
- Reference issue numbers when applicable: `fix: resolve auth redirect loop [{{BRANCH_PREFIX}}-42]`.
- One logical change per commit. Don't mix features with refactors.

### Pull Requests

- Title: same format as commits (`feat: add battle card export`).
- Description: use the template with Summary and Test Plan sections.
- Keep PRs focused — one feature or fix per PR.
- All checks must pass before merge.

### Code Review

- Review for correctness, security, and clarity.
- Prefer suggesting changes over blocking on style (formatters handle formatting).
- Check that new data access has proper authorization.

## Error Handling

- Never swallow errors silently. Log or surface them.
- Service/data functions should throw errors. Let the caller decide how to handle them.
- Validate user input at system boundaries (routes, API handlers).

## Security

- Authorization checks on every data access path.
- Never expose secret keys to the client.
- Validate all user input before database operations.
- Use parameterized queries. Never concatenate user input into SQL.
- Sanitize URLs and external content before rendering.
