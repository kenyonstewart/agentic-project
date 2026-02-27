# Git & GitHub Conventions

Standards for git workflow and GitHub practices. Copy relevant sections into CONVENTIONS.md or module READMEs.

## Branching

| Branch            | Purpose                                   |
| ----------------- | ----------------------------------------- |
| `main`            | Production. Protected. Deploy target.     |
| `develop`         | Integration branch. PRs merge here first. |
| `feature/<name>`  | New features. Branch from `develop`.      |
| `fix/<name>`      | Bug fixes. Branch from `develop`.         |
| `chore/<name>`    | Tooling, deps, config changes.            |
| `refactor/<name>` | Code restructuring. No behavior change.   |

## Commits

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
- Reference issue numbers when applicable: `fix: resolve auth redirect loop [PRJ-42]`.
- One logical change per commit. Don't mix features with refactors.

## Pull Requests

- Title: same format as commits (`feat: add user export`).
- Description: use the template with Summary and Test Plan sections.
- Keep PRs focused — one feature or fix per PR.
- All checks must pass before merge.

## Code Review

- Review for correctness, security, and clarity.
- Prefer suggesting changes over blocking on style (formatters handle formatting).
- Check that new data access has proper authorization.
