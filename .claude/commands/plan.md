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
   - **Dependencies:** Check Linear for related tickets in the **{{TEAM_NAME}}** team. List any prerequisite work.
   - **Decomposition:** Break the approach into ordered, agent-sized tickets (50-200 lines of change each). Use the task type tags: [Feature], [Fix], [Chore], [Migration], [Pipeline]. Include estimates (S/M/L/XL).
   - **Verification:** Define end-to-end acceptance criteria for the whole feature.
   - **Open Questions:** List anything unresolved.
4. Set status to "Draft" if open questions remain, "Ready" if everything is resolved.
5. Save the file and commit:
   ```bash
   git add specs/{name}.md
   git commit -m "docs: add plan for {feature-name}"
   git push
   ```
6. If status is "Ready," ask: "Plan is ready. Generate Linear tickets now? (run /plan-to-tickets)"

## If refining an existing plan:

1. Ask the user which plan file to refine (or list what's in `specs/`).
2. Read the current plan. Show the status and any open questions.
3. Walk through the user's requested changes.
4. If all open questions are resolved and decomposition is complete, offer to change status to "Ready."
5. Commit changes.
