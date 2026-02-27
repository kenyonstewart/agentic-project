# Example: CONVENTIONS.md (BI Platform)

> This is a real-world example of a fully fleshed-out CONVENTIONS.md from a competitive intelligence SaaS platform built with React Router v7, Supabase, and Tailwind CSS v4. Use it as reference when writing your own project-specific conventions.

---

# Coding Conventions

## TypeScript

### General

- Strict mode enabled. No `any` unless behind a relaxed ESLint override (lib/workers code only).
- Prefer `interface` for object shapes, `type` for unions and intersections.
- Use explicit return types on exported functions. Inferred types are fine for internal helpers.
- Prefer `unknown` over `any` for untyped data. Narrow with type guards.
- Nullability: use `T | null` for values that can be absent. Avoid `undefined` in return types — use `null`.

### Naming

| Thing                | Convention              | Example                          |
| -------------------- | ----------------------- | -------------------------------- |
| Files (components)   | kebab-case              | `competitor-card.tsx`            |
| Files (types, utils) | kebab-case              | `ci-queries.ts`                  |
| Files (routes)       | flat dot notation       | `competitors.$id.edit.tsx`       |
| Components           | PascalCase              | `CompetitorCard`                 |
| Props interfaces     | `{Component}Props`      | `CompetitorCardProps`            |
| Hooks                | `use` prefix            | `useAuth`, `useTheme`            |
| Constants            | UPPER_SNAKE_CASE        | `MAX_RETRY_COUNT`                |
| Type aliases         | PascalCase              | `ThreatLevel`, `ClaimStatus`     |
| Enum-like unions     | PascalCase values       | `'active' \| 'inactive'`         |
| DB query functions   | camelCase verb+noun     | `getCompetitors`, `approveClaim` |
| Booleans             | `is`/`has`/`can` prefix | `isActive`, `hasPermission`      |

### Imports

Order imports in this sequence, separated by blank lines:

```ts
// 1. React / framework
import { useState } from "react";
import { Link, useNavigate } from "react-router";
import type { Route } from "./+types/filename";

// 2. Context and middleware
import { supabaseContext, userContext } from "../context";
import { ensureCIAccess } from "@/lib/middleware/ci-access";

// 3. Server/data (queries, services)
import { getCompetitors } from "@/lib/server/db/ci-queries";

// 4. Components (UI primitives, then domain components)
import { Card, CardContent } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { CompetitorCard } from "@/components/ci/competitor-card";

// 5. Icons
import { Plus, Search, AlertTriangle } from "lucide-react";

// 6. Types (type-only imports last)
import type { CompetitorWithStats, CompetitorFilters } from "@/lib/types/ci";
```

Use `@/` path alias for all imports outside the current directory. Use relative imports only within the same feature folder.

### Type Definitions

Organize type files with section dividers:

```ts
// ============================================================
// Competitor Types
// ============================================================

export interface Competitor {
  id: string;
  company_name: string;
  status: "active" | "inactive" | "archived";
  created_at: string;
  updated_at: string;
}

// Extended type with aggregated data
export interface CompetitorWithStats extends Competitor {
  product_count: number;
  feature_count: number;
  threat_score?: number | null;
}

// Mutation types (paired with base type)
export interface CompetitorInsert {
  company_name: string;
  status?: "active" | "inactive";
  website_url?: string | null;
}

export interface CompetitorUpdate {
  company_name?: string;
  status?: "active" | "inactive" | "archived";
}
```

Always create paired Insert/Update types alongside base types.

## React

### Components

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

### Hooks

- Extract reusable logic into custom hooks in `src/hooks/` or colocate with components.
- Always prefix with `use`.
- Return objects (not arrays) when returning multiple values.

### State

- Use `useState` for local component state.
- Use React Router `loaderData` for server-fetched data (not client-side fetching on mount).
- Use TanStack Query only for polling, real-time updates, or client-side mutations outside of route actions.
- Never store derived data in state — compute it inline or with `useMemo`.

### Context

Use React Router's `createContext()` for middleware → loader data. Use React's `createContext()` for client-side providers (auth, theme).

```ts
// React Router context (server middleware)
import { createContext } from "react-router";
export const supabaseContext = createContext<SupabaseClient>();

// React context (client providers)
import { createContext, useContext } from "react";
const ThemeCtx = createContext<ThemeContext>(defaultValue);
export function useTheme() {
  return useContext(ThemeCtx);
}
```

## React Router v7

### Route Modules

Every route file can export: `loader`, `action`, `default` (component), `ErrorBoundary`.

```tsx
import type { Route } from "./+types/filename";

// Server-side data fetching
export async function loader({ request, context }: Route.LoaderArgs) {
  const supabase = context.get(supabaseContext)!;
  const user = context.get(userContext)!;
  await ensureCIAccess(supabase, user); // CI routes only

  const url = new URL(request.url);
  const page = parseInt(url.searchParams.get("page") || "1");

  const data = await queryFunction(supabase, filters);
  return { data };
}

// Server-side mutation handling
export async function action({ request, context }: Route.ActionArgs) {
  const formData = await request.formData();
  const intent = formData.get("intent") as string;

  try {
    switch (intent) {
      case "approve":
        await approveClaim(supabase, claimId, userId);
        break;
      default:
        return { success: false, error: "Unknown action" };
    }
    return { success: true };
  } catch (error) {
    return {
      success: false,
      error: error instanceof Error ? error.message : "Failed",
    };
  }
}

// Client-side component
export default function Page({ loaderData }: Route.ComponentProps) {
  const { data } = loaderData;
  return <div>...</div>;
}
```

### Actions

- Use the `intent` pattern for routes that handle multiple mutations.
- Return `{ success: boolean, error?: string }` from actions.
- Use `useFetcher` for mutations that don't require navigation.

```tsx
const fetcher = useFetcher();
fetcher.submit({ intent: "approve", claimId: id }, { method: "POST" });
```

### Resource Routes

API-only routes export `loader`/`action` with no default component:

```tsx
// routes/api.features.tsx
export async function action({ request, context }: Route.ActionArgs) {
  // Handle POST, PATCH, DELETE
}
```

### Layout Routes

Parent routes render `<Outlet />` for nested content:

```tsx
export default function SettingsLayout() {
  return (
    <div className="flex">
      <Sidebar />
      <main>
        <Outlet />
      </main>
    </div>
  );
}
```

## Styling

### Tailwind CSS v4

- Use utility classes directly. No custom CSS unless defining theme variables.
- Use `cn()` utility for conditional class merging.
- Responsive: mobile-first (`sm:`, `md:`, `lg:`).
- Dark mode: use semantic CSS variables (e.g., `bg-background`, `text-foreground`), not `dark:` prefix.
- Spacing: prefer Tailwind's scale (`p-4`, `gap-6`, `mb-8`). Avoid arbitrary values.

```tsx
import { cn } from "@/lib/utils/cn";

<div
  className={cn(
    "rounded-lg border p-4",
    isActive && "border-primary bg-primary/5",
    className,
  )}
/>;
```

### shadcn/ui

- Import from `@/components/ui/`.
- Use the component API as designed — don't override internal styles.
- Compose with `Card`, `Badge`, `Button`, `Input`, `Label`, `Select`, `Tabs`, `Dialog`, `Sheet`, `Table`.
- Add new shadcn components via `npx shadcn@latest add <component>`.
- Configuration: `components.json` — new-york style, slate base, `rsc: false`.

### Icons

- Use `lucide-react` exclusively.
- Size with `className="h-4 w-4"` (not the `size` prop).
- Import individual icons, not the entire library.

## Supabase

### Queries

- Always pass `SupabaseClient` as the first parameter — never import a global client.
- RLS is always active for user-scoped queries. No manual `org_id` filtering needed.
- Use PostgREST join syntax for related data.
- Build queries incrementally with conditional filters.
- Always handle the error case.

```ts
export async function getCompetitors(
  supabase: SupabaseClient,
  filters?: CompetitorFilters,
): Promise<CompetitorWithStats[]> {
  let query = supabase
    .from("ci_competitors")
    .select("*, products:ci_products(id, status)", { count: "exact" });

  if (filters?.status) query = query.eq("status", filters.status);
  if (filters?.search)
    query = query.ilike("company_name", `%${filters.search}%`);

  const { data, error } = await query.order("company_name");
  if (error) throw error;
  return data as CompetitorWithStats[];
}
```

### Auth

- Always use `getUser()` to validate against the auth server. Never use `getSession()`.
- Server client: created per-request in middleware from cookies.
- Browser client: created on demand from `window.ENV` credentials.

### Migrations

File naming: `YYYYMMDD000001_description.sql`

```sql
-- 1. Add new columns
ALTER TABLE public.ci_competitors
  ADD COLUMN IF NOT EXISTS threat_score NUMERIC(3,1);

-- 2. Enable RLS
ALTER TABLE public.new_table ENABLE ROW LEVEL SECURITY;

-- 3. Create RLS policy
CREATE POLICY table_org_isolation ON public.new_table
  FOR ALL USING (org_id = public.user_org_id());

-- 4. Create trigger
CREATE TRIGGER set_updated_at
  BEFORE UPDATE ON public.new_table
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

Rules:

- Always use `IF NOT EXISTS` / `IF EXISTS` for safety.
- Always enable RLS on new tables.
- Always add the `update_updated_at_column()` trigger.
- Include `org_id` on every tenant-scoped table.

## Git & GitHub

### Branching

| Branch           | Purpose                                                    |
| ---------------- | ---------------------------------------------------------- |
| `main`           | Production. Protected. Deploy target.                      |
| `develop`        | Integration branch. PRs merge here first.                  |
| `feature/<name>` | New features. Branch from `develop`.                       |
| `fix/<name>`     | Bug fixes. Branch from `develop` (or `main` for hotfixes). |
| `chore/<name>`   | Tooling, deps, config changes.                             |

### Commits

Follow Conventional Commits:

```
<type>: <description>

[optional body]
```

Types: `feat`, `fix`, `chore`, `refactor`, `docs`, `test`, `style`

Rules:

- Use present tense, imperative mood: "add feature" not "added feature".
- Keep the first line under 72 characters.
- Reference issue numbers when applicable: `fix: resolve auth redirect loop (#42)`.
- One logical change per commit.

### Pull Requests

- Title: same format as commits.
- Description: use the template with Summary and Test Plan sections.
- Keep PRs focused — one feature or fix per PR.
- All checks must pass before merge.
- Squash merge to `develop`. Merge commit from `develop` to `main`.

### Code Review

- Review for correctness, security (RLS, auth), and clarity.
- Prefer suggesting changes over blocking on style.
- Check that new tables have RLS policies.
- Check that new routes call `ensureCIAccess` if they're CI module routes.
- Check that `getUser()` is used instead of `getSession()`.

## Error Handling

### Routes

- Loaders: throw `Response` objects for HTTP errors. React Router catches them in `ErrorBoundary`.
- Actions: return `{ success: false, error: message }`. Don't throw — let the UI show the error inline.
- Never swallow errors silently. Log or surface them.

### Services

- Throw errors from service functions. Let the caller decide how to handle them.
- Always check the Supabase `error` object.

```ts
const { data, error } = await supabase.from("table").select();
if (error) throw error;
```

## Security

- RLS is the primary security boundary. Every table must have RLS enabled with org isolation policies.
- Never expose `SUPABASE_SECRET_KEY` or service role keys to the client.
- Validate all user input in actions before database operations.
- Use parameterized queries (Supabase client handles this). Never concatenate user input into SQL.
- Sanitize URLs and external content before rendering.
- Auth cookies are httpOnly and managed by `@supabase/ssr`.

## File Organization

### When to create a new file

- **Component**: when reused in 2+ places, or exceeds ~100 lines of JSX.
- **Type**: add to the existing domain type file. Only create a new file for a new domain.
- **Query**: add to `ci-queries.ts` for CI queries. Create a new query file only for a new domain.
- **Route**: one file per URL path.
- **Utility**: add to existing utils file. New file only for a genuinely distinct concern.

### Where files go

| What                 | Where                      |
| -------------------- | -------------------------- |
| Route pages          | `src/app/routes/`          |
| shadcn/ui primitives | `src/components/ui/`       |
| CI domain components | `src/components/ci/`       |
| CI form components   | `src/components/ci/forms/` |
| Layout components    | `src/components/layout/`   |
| Settings components  | `src/components/settings/` |
| Type definitions     | `src/lib/types/`           |
| DB query functions   | `src/lib/server/db/`       |
| Service layer        | `src/lib/services/`        |
| Shared utilities     | `src/lib/utils/`           |
| React providers      | `src/lib/providers/`       |
| Supabase clients     | `src/lib/supabase/`        |
| SQL migrations       | `supabase/migrations/`     |
