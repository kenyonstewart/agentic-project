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

- `path/to/new/file.ts` — new file
- `path/to/existing/file.ts` — modification description

### Dependencies

What must exist before this work can start?

- [ ] [Ticket-ID] Some prerequisite ticket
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

1. **[Migration] Description of schema change**
   - Type: Migration
   - Files: `packages/supabase/migrations/XXXXX_description.sql`
   - Must include: [specific requirements]
   - Estimate: S

2. **[Feature] Description of feature work**
   - Type: Feature
   - Files: `apps/web/src/components/example.tsx`
   - Depends on: #1
   - Must include: [specific requirements]
   - Estimate: M

3. **[Feature] Description of integration work**
   - Type: Feature
   - Files: `apps/web/src/routes/example.tsx`
   - Depends on: #2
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
