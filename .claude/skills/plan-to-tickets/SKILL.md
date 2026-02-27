---
name: plan-to-tickets
description: Read a feature plan from specs/ and generate properly-templated Linear tickets as child issues under an epic. Use after a plan reaches "Ready" status.
---

# Plan to Tickets

Given a plan file path (e.g., `specs/pricing-comparison.md`):

1. **Read the plan file.** Verify status is "Ready." If still "Draft," stop and tell the user there are unresolved open questions.

2. **Create or find the Linear epic:**
   - Search for an existing epic matching the feature name in the **{{TEAM_NAME}}** team.
   - If none exists, create one with:
     - Title: the feature name from the plan's `# Feature:` heading
     - Description: first 2-3 sentences of the Problem section + `Full plan: see specs/{filename}.md`
     - Team: **{{TEAM_NAME}}** (do not set a project — the user assigns projects manually or via Linear defaults)
     - Priority: inherit from user or default to Normal

3. **Generate child tickets from the Decomposition section:**
   For each numbered item in the plan's Decomposition:

   a. Determine the ticket type from the bracket tag: [Feature], [Fix], [Chore], [Migration], [Pipeline]
   b. Use the matching task spec template to structure the ticket:

   **What:** The description from the decomposition item
   **Where:** File paths listed in the item (cross-reference with the plan's "Files to Create/Modify" section)
   **Acceptance Criteria:** Derive from the item's "Must..." requirements
   **Verification:**
   <!-- Replace with your project's verification commands per package --> - For web: Run build and type check - For migrations: Verify migration runs cleanly - For pipelines: Verify compilation passes - Add any feature-specific checks from the plan's Verification section

   c. **Resolve dependencies (explicit AND implicit):**

   First, apply explicit dependencies: if the item says "Depends on: #N," add a "blocked by" relation.

   Then, infer implicit dependencies by analyzing the decomposition order and file paths:
   - **Migration → everything else.** Any ticket that touches frontend or pipeline code and references a table/type created in a Migration ticket is blocked by that migration.
   - **Shared types/schemas → consumers.** If ticket #1 creates a type, component, or utility in a shared location and ticket #4 imports from that location, #4 is blocked by #1.
   - **API/edge function → frontend.** If a ticket creates an API route or edge function and another ticket builds UI that calls it, the UI ticket is blocked by the API ticket.
   - **Pipeline → data consumers.** If a ticket creates or modifies an extraction pipeline and another ticket builds UI that displays the extracted data, the UI ticket is blocked by the pipeline ticket.

   When in doubt about an implicit dependency, **add the blocker.** A ticket that waits unnecessarily costs nothing. A ticket that runs before its dependency exists wastes an entire agent cycle.

   After resolving all dependencies, verify there are no circular references. If found, flag them to the user and stop.

   d. Set estimate if provided (S=1, M=2, L=3, XL=5)
   e. Set priority to match the epic
   f. Set status to "Todo"
   g. Add to the epic as a child issue (child tickets inherit team from the epic)

4. **Set ticket order:** Priority ordering should match the decomposition numbering (ticket #1 is highest priority within the set).

5. **Update the plan file:**
   - Change status from "Ready" to "In Progress"
   - Append a "## Generated Tickets" section listing each ticket identifier and title:
     ```
     ## Generated Tickets
     - {{BRANCH_PREFIX}}-50: Add pricing_plans table
     - {{BRANCH_PREFIX}}-51: PricingMatrix component
     - {{BRANCH_PREFIX}}-52: Pricing comparison route
     ```

6. **Commit the updated plan file:**

   ```bash
   git add specs/{filename}.md
   git commit -m "chore: generate tickets for {feature-name} plan"
   git push
   ```

7. **Report:** Show the user a summary — epic link, ticket count, any items that couldn't be converted (e.g., missing file paths) and need manual spec completion.

## Quality Checks

Before creating each ticket, verify:

- [ ] Has specific file paths (not just "the frontend")
- [ ] Has verification commands (not just "verify it works")
- [ ] Acceptance criteria are testable (not just "should be good")

If a decomposition item is too vague, skip it, create it as a Backlog ticket with a comment: "Needs spec refinement: missing [file paths | acceptance criteria | verification]. See plan: specs/{filename}.md"
