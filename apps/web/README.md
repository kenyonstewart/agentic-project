# {{PROJECT_NAME}} — Web Application

Frontend application for {{PROJECT_NAME}}.

## Tech Stack

<!-- Replace with your actual stack -->

- **Runtime:** Node.js
- **Language:** TypeScript (strict mode)
- **Framework:** React
- **Styling:** Tailwind CSS
- **Build:** Vite
- **Testing:** Vitest, Playwright

## Setup

```bash
# From repo root
npm install

# From this directory
npm run dev
```

## Commands

<!-- Replace with your actual commands -->

```bash
npm run dev                # Development server (background task for agents)
npm run build              # Production build
npm run check              # Type checking
npm run lint               # Linting
npm run test               # Unit tests (Vitest)
npx playwright test        # E2E tests (requires dev server running)
```

## Verification

Before opening a PR, run from this directory:

```bash
npm run build              # Build passes
npm run check              # Type check passes
npm run test               # Unit tests pass
npm run lint               # No lint errors
npx playwright test        # E2E tests pass (if E2E tests exist for changed areas)
```

## Conventions

<!-- Source: docs/conventions/typescript.md -->

### TypeScript

#### General

- Strict mode enabled. No `any` unless behind a relaxed ESLint override.
- Prefer `interface` for object shapes, `type` for unions and intersections.
- Use explicit return types on exported functions. Inferred types are fine for internal helpers.
- Prefer `unknown` over `any` for untyped data. Narrow with type guards.
- Nullability: use `T | null` for values that can be absent. Avoid `undefined` in return types — use `null`.

#### Naming

| Thing                | Convention              | Example                     |
| -------------------- | ----------------------- | --------------------------- |
| Files (components)   | kebab-case              | `user-card.tsx`             |
| Files (types, utils) | kebab-case              | `user-queries.ts`           |
| Components           | PascalCase              | `UserCard`                  |
| Props interfaces     | `{Component}Props`      | `UserCardProps`             |
| Hooks                | `use` prefix            | `useAuth`, `useTheme`       |
| Constants            | UPPER_SNAKE_CASE        | `MAX_RETRY_COUNT`           |
| Type aliases         | PascalCase              | `UserRole`, `TaskStatus`    |
| Enum-like unions     | PascalCase values       | `'active' \| 'inactive'`    |
| DB query functions   | camelCase verb+noun     | `getUsers`, `createTask`    |
| Booleans             | `is`/`has`/`can` prefix | `isActive`, `hasPermission` |

#### Imports

Order imports in this sequence, separated by blank lines:

```ts
// 1. React / framework
import { useState } from "react";

// 2. Third-party libraries

// 3. Internal modules (absolute imports)

// 4. Components

// 5. Types (type-only imports last)
```

#### Type Definitions

Organize type files with section dividers:

```ts
// ============================================================
// User Types
// ============================================================

export interface User {
  id: string;
  name: string;
  status: "active" | "inactive";
  created_at: string;
  updated_at: string;
}

// Mutation types (paired with base type)
export interface UserInsert {
  name: string;
  status?: "active" | "inactive";
}

export interface UserUpdate {
  name?: string;
  status?: "active" | "inactive";
}
```

Always create paired Insert/Update types alongside base types.

<!-- Source: docs/conventions/react.md -->

### React

#### Components

- One exported component per file. Collocated internal helpers are fine.
- Use `function` declarations for components, not arrow functions.
- Props interface defined above the component, exported if used elsewhere.
- Destructure props in the function signature with defaults inline.

```tsx
interface StatsCardProps {
  title: string
  value: number | string
  icon?: React.ReactNode
  trend?: number
}

export function StatsCard({ title, value, icon, trend }: StatsCardProps) {
  return (...)
}
```

#### Hooks

- Extract reusable logic into custom hooks.
- Always prefix with `use`.
- Return objects (not arrays) when returning multiple values.

#### State

- Use `useState` for local component state.
- Use server-side data loading patterns for fetched data (not client-side fetching on mount).
- Never store derived data in state — compute it inline or with `useMemo`.

<!-- Source: docs/conventions/css-tailwind.md -->

### Styling

- Utility-first: use Tailwind classes directly in markup. No custom CSS unless defining theme variables.
- Use a class merging utility (e.g., `cn()`) for conditional classes.
- Responsive: mobile-first (`sm:`, `md:`, `lg:`).
- Dark mode: use semantic CSS variables (e.g., `bg-background`, `text-foreground`), not manual `dark:` prefixes.
- Spacing: prefer Tailwind's scale (`p-4`, `gap-6`, `mb-8`). Avoid arbitrary values.

### Error Handling

- Never swallow errors silently. Log or surface them.
- Service/data functions should throw errors. Let the caller decide how to handle them.
- Validate user input at system boundaries (routes, API handlers).

### File Organization

#### When to create a new file

- **Component**: when reused in 2+ places, or exceeds ~100 lines of JSX.
- **Type**: add to the existing domain type file. Only create a new file for a new domain.
- **Query/service**: add to the existing domain query file. New file only for a new domain.
- **Route/page**: one file per URL path.
- **Utility**: add to existing utils file. New file only for a genuinely distinct concern.

<!-- Add a "Where files go" table mapping file types to directories -->
<!-- See docs/example-conventions.md for a complete real-world example -->

<!-- Source: docs/conventions/testing-vitest.md, docs/conventions/testing-playwright.md -->

### Testing

#### Testing Tiers

| Change Type                               | Testing Approach        | When                                                  |
| ----------------------------------------- | ----------------------- | ----------------------------------------------------- |
| Hooks, utils, query functions, transforms | **Strict TDD**          | Always — write one failing test, make it pass, repeat |
| React components with behavior            | **Build-first**         | Build the component, then add behavior tests          |
| E2E flows (multi-page, auth, forms)       | **Post-implementation** | Write after the feature works end-to-end              |
| Pure layout, config, type definitions     | **No tests needed**     | Skip — no behavioral logic to verify                  |

#### Strict TDD Protocol

For hooks, utilities, query functions, data transforms, and validators:

1. Write ONE failing test for the smallest next behavior.
2. Run it. Confirm it fails and the failure message matches your intent.
3. Write the minimum code to make that single test pass.
4. Run all tests. Confirm everything is green.
5. Refactor if needed, keeping tests green.
6. Repeat from step 1 for the next behavior.

**One test at a time.** Writing a batch of tests then implementing all at once defeats TDD's design benefit.

#### Build-First Component Testing

For React components with interactive behavior:

1. Build the component until it renders correctly.
2. Add behavior tests using `@testing-library/react` for user interactions, conditional rendering, and callback props.
3. Do NOT test layout, styling, or framework internals — those are covered by E2E or visual regression.

#### Unit Tests (Vitest)

- Test files: `*.test.ts` / `*.test.tsx`, colocated with source or in `__tests__/`
- Mirror source file names: `user-queries.ts` → `user-queries.test.ts`
- Use `describe`/`it` blocks. Name `it` blocks after expected behavior.
- Mock at module boundaries (external services, APIs), not internal functions.
- Always restore mocks in `afterEach`.

What to test: business logic, data transforms, custom hooks, utilities, error paths.
What NOT to test: framework internals, styling, trivial getters, third-party behavior.

```ts
describe("getUsers", () => {
  it("returns only active users", async () => {
    const supabase = createMockClient();
    const result = await getUsers(supabase, { status: "active" });
    expect(result).toHaveLength(2);
  });
});
```

#### E2E Tests (Playwright)

- Test files: `e2e/*.spec.ts`
- Use `data-testid` attributes for selectors (most stable).
- Never use `waitForTimeout` — use Playwright's auto-waiting and auto-retrying matchers.
- Use page object patterns for complex flows.

When to use E2E vs unit: multi-page flows, auth flows, form submissions with server interaction → E2E. Everything else → unit.

#### Dev Server for Testing

The dev server (`npm run dev`) must be running for E2E tests. Agents should start it as a background task before running Playwright tests. Playwright config can also auto-start it via the `webServer` option.
