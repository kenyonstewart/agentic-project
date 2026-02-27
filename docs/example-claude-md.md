# Example: CLAUDE.md (BI Platform)

> This is a real-world example of a fully fleshed-out CLAUDE.md from a competitive intelligence SaaS platform. Use it as reference when writing your own project-specific CLAUDE.md.

---

# CLAUDE.md

Multi-tenant competitive intelligence SaaS platform. Monitors competitors via automated scraping, AI-powered feature extraction, and change tracking.

## Monorepo Structure

```
bi-platform/                        # Root — git ops, workspace config, npm install
├── apps/web/                       # React Router app (dev/build/check/lint/test)
├── packages/supabase/              # Database migrations, edge functions, seed data
└── packages/pipelines/             # Future Python/Modal data pipelines (placeholder)
```

**Working directory rules:**

- **Git** (commit, branch, status, PR): repo root
- **Web app** (dev, build, check, lint, test, deploy): `cd apps/web`
- **Supabase CLI** (migrations, types, functions): `cd packages/supabase` or `npm run supabase` from root
- **npm install**: repo root (workspaces mode — installs to root `node_modules/`)

## Platform

- **Framework:** React Router v7 (framework mode, SSR, `v8_middleware`)
- **Runtime:** Cloudflare Workers (`@cloudflare/vite-plugin`)
- **Language:** TypeScript 5.9, React 19, strict mode
- **Database:** Supabase (PostgreSQL + Auth + RLS)
- **Styling:** Tailwind CSS v4, shadcn/ui (new-york style), Radix primitives
- **Build:** Vite 6, `@react-router/dev`, `@react-router/fs-routes`
- **Data:** TanStack Query (client caching), TanStack Table (data grids)
- **Forms:** React Hook Form + Zod validation
- **Icons:** lucide-react
- **Workspaces:** npm workspaces — root `package.json` has `"workspaces": ["apps/*"]`

## Commands

All web app commands run from `apps/web/`:

```bash
npm run dev           # Dev server (react-router dev + Cloudflare proxy)
npm run build         # Production build (react-router build)
npm run preview       # Local Cloudflare Workers preview (wrangler dev)
npm run deploy        # Build + deploy to Cloudflare
npm run check         # react-router typegen + tsc --noEmit
npm run lint          # ESLint
npm run format        # Prettier --write
npm run test          # Vitest (watch mode)
npm run test:run      # Vitest (single run)
```

From repo root:

```bash
npm install           # Install all workspace deps
npm run supabase -- <command>  # Supabase CLI (--workdir packages/supabase)
```

**Pre-commit:** `cd apps/web && npm run check && npm run lint && npm run build`

## Architecture

### Multi-Tenant Isolation

Every table has `org_id` + RLS policies. The helper `public.user_org_id()` extracts org from JWT. Service role workers bypass RLS and MUST filter by `org_id` manually.

### Auth Flow

1. Request hits `workers/app.ts` → creates `RouterContextProvider` with Cloudflare env
2. Root middleware (`src/app/root.tsx`) creates Supabase server client from cookies
3. Validates user via `getUser()`, redirects unauthenticated to `/auth`
4. Sets typed contexts: `supabaseContext`, `userContext`, `responseHeadersContext`
5. Root loader fetches org membership, permissions, navigation
6. `window.ENV` injects Supabase credentials for browser client

### Role Permissions

| Action         | Owner | Admin | Member | Viewer |
| -------------- | ----- | ----- | ------ | ------ |
| View data      | Y     | Y     | Y      | Y      |
| Create/Edit    | Y     | Y     | Y      | N      |
| Delete         | Y     | Y     | N      | N      |
| Manage users   | Y     | Y     | N      | N      |
| Manage billing | Y     | N     | N      | N      |

## Route Patterns

Routes use React Router v7 flat file convention in `src/app/routes/`:

```
_index.tsx                        # Dashboard (/)
auth.tsx                          # Login (/auth)
competitors._index.tsx            # List (/competitors)
competitors.$id.edit.tsx          # Edit (/competitors/:id/edit)
competitors.new.tsx               # Create (/competitors/new)
settings.tsx                      # Layout route with sidebar
settings.organization.general.tsx # Nested under settings layout
api.features.tsx                  # Resource route (no component, loader/action only)
```

**Route module pattern:**

```tsx
export async function loader({ request, context }: Route.LoaderArgs) {
  const supabase = context.get(supabaseContext)!
  const user = context.get(userContext)!
  await ensureCIAccess(supabase, user)
  const data = await queryFunction(supabase, ...)
  return { data }
}

export async function action({ request, context }: Route.ActionArgs) {
  const formData = await request.formData()
  // ... mutate data
}

export default function Page({ loaderData }: Route.ComponentProps) {
  return <Component data={loaderData.data} />
}
```

## Design Patterns

**Supabase queries** — `SupabaseClient` as first arg, RLS handles org isolation:

```ts
export async function getCompetitors(
  supabase: SupabaseClient,
  filters?: CompetitorFilters,
);
```

**CI module access** — every CI route loader calls `ensureCIAccess(supabase, user)` which validates org membership + module permissions.

**Env vars** — server reads from Cloudflare `env` bindings; client reads from `window.ENV` (injected by root loader) with `import.meta.env.VITE_*` fallback.

**Typed contexts** — `createContext()` from react-router for middleware → loader data passing:

```ts
const supabase = context.get(supabaseContext)!;
```

## Design System

**shadcn/ui config:** new-york style, slate base color, `rsc: false`, CSS variables enabled.

**Theme:** light/dark via CSS custom properties in `globals.css`. `ThemeProvider` persists to localStorage, respects system preference.

**Utility:** `cn()` from `src/lib/utils/cn.ts` — merges Tailwind classes via `clsx` + `tailwind-merge`.

**Icons:** `lucide-react` exclusively.

## Database

- **RLS helper:** `public.user_org_id()` (JWT or org_members lookup)
- **Trigger:** `update_updated_at_column()` (auto-updates `updated_at`)
- **26 migrations** in `packages/supabase/migrations/`
- **Key tables:** organizations, org_members, ci_competitors, ci_news_items, ci_quarterly_analyses, ci_battle_cards, ci_claims, ci_claim_reviews, ci_pipeline_runs, products, product_features, pricing_plans
- **Auth:** Always use `getUser()` (validates with auth server), never `getSession()`

## Git Workflow

### Branching

- **Default branch:** `develop` — all work branches from and PRs target `develop`
- **`main`:** Release-only. Never commit or PR directly to `main`.
- **Branch naming:** `{type}/CI-{ticket#}-{short-description}`

### Commits

- Use conventional commits: `feat:`, `fix:`, `chore:`
- Reference Linear ticket: `feat: add competitor scraper [CI-42]`

### Pull Requests

- One PR per task. Title matches the Linear ticket title.
- Target `develop` always.

### Rules

- Never rebase or force-push shared branches.
- If you encounter merge conflicts with `develop`, stop and comment on the Linear ticket requesting help.

## Important Files

| File                                       | Purpose                                                   |
| ------------------------------------------ | --------------------------------------------------------- |
| `apps/web/workers/app.ts`                  | Cloudflare Workers entry, creates RouterContextProvider   |
| `apps/web/src/app/root.tsx`                | Middleware (auth), loader (org/perms), layout (providers) |
| `apps/web/src/app/context.ts`              | Typed contexts for cloudflare, supabase, user, headers    |
| `apps/web/src/lib/server/db/ci-queries.ts` | All CI database queries (940 lines)                       |
| `apps/web/src/lib/server/permissions.ts`   | RBAC permission logic                                     |
| `apps/web/src/lib/middleware/ci-access.ts` | CI module access validation                               |
| `apps/web/src/lib/types/ci.ts`             | All CI TypeScript interfaces + utility functions          |
| `packages/supabase/config.toml`            | Supabase project configuration                            |
