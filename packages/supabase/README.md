# {{PROJECT_NAME}} — Database & Backend

Database migrations, edge functions, and backend services for {{PROJECT_NAME}}.

## Tech Stack

<!-- Replace with your actual stack -->

- **Language:** TypeScript (strict mode), SQL
- **Database:** Supabase (PostgreSQL)
- **Auth:** Supabase Auth
- **Edge Functions:** Deno
- **Testing:** Vitest

## Setup

<!-- Replace with your database setup instructions -->

```bash
# Example: Supabase
npx supabase start
npx supabase db reset
```

## Commands

<!-- Replace with your actual commands -->

```bash
npx supabase start           # Start local Supabase (background task for agents)
npx supabase stop            # Stop local Supabase
npx supabase db reset         # Reset database with migrations
npx supabase db diff          # Generate migration from schema changes
npx supabase functions serve  # Serve edge functions locally
npx supabase gen types        # Generate TypeScript types from schema
npm run test                  # Unit tests (Vitest)
```

## Migrations

Place migration files in `migrations/` with the naming convention:

```
YYYYMMDDHHMMSS_description.sql
```

## Verification

Before opening a PR, run from this directory:

```bash
npx supabase db reset         # Migrations apply cleanly
npx tsc --noEmit              # TypeScript compiles (if applicable)
npm run test                  # Unit tests pass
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
| Files (types, utils) | kebab-case              | `user-queries.ts`           |
| Constants            | UPPER_SNAKE_CASE        | `MAX_RETRY_COUNT`           |
| Type aliases         | PascalCase              | `UserRole`, `TaskStatus`    |
| DB query functions   | camelCase verb+noun     | `getUsers`, `createTask`    |
| Booleans             | `is`/`has`/`can` prefix | `isActive`, `hasPermission` |

#### Imports

Order imports in this sequence, separated by blank lines:

```ts
// 1. Framework / Supabase
import { SupabaseClient } from "@supabase/supabase-js";

// 2. Third-party libraries

// 3. Internal modules

// 4. Types (type-only imports last)
```

#### Type Definitions

Organize type files with section dividers. Always create paired Insert/Update types alongside base types.

```ts
export interface User {
  id: string;
  name: string;
  status: "active" | "inactive";
  created_at: string;
  updated_at: string;
}

export interface UserInsert {
  name: string;
  status?: "active" | "inactive";
}

export interface UserUpdate {
  name?: string;
  status?: "active" | "inactive";
}
```

<!-- Source: docs/conventions/supabase.md -->

### Supabase

#### Queries

- Always pass `SupabaseClient` as the first parameter — never import a global client.
- RLS is always active for user-scoped queries. No manual org/user filtering needed when RLS policies are properly configured.
- Use PostgREST join syntax for related data.
- Build queries incrementally with conditional filters.
- Always handle the error case.

```ts
export async function getItems(
  supabase: SupabaseClient,
  filters?: ItemFilters,
): Promise<Item[]> {
  let query = supabase
    .from("items")
    .select("*, related:related_items(id, status)", { count: "exact" });

  if (filters?.status) query = query.eq("status", filters.status);
  if (filters?.search) query = query.ilike("name", `%${filters.search}%`);

  const { data, error } = await query.order("name");
  if (error) throw error;
  return data as Item[];
}
```

#### Auth

- Always use `getUser()` to validate against the auth server. Never use `getSession()` for auth validation.
- Server client: created per-request in middleware from cookies.
- Browser client: created on demand from environment credentials.

#### Migrations

File naming: `YYYYMMDDHHMMSS_description.sql`

```sql
-- 1. Add new columns
ALTER TABLE public.items
  ADD COLUMN IF NOT EXISTS score NUMERIC(3,1);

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

#### Edge Functions

- One function per file in `supabase/functions/`.
- Use Deno's built-in `serve()` pattern.
- Validate request method and content type.
- Return proper HTTP status codes and JSON responses.
- Use the service role client only when bypassing RLS is intentional and documented.

### Error Handling

- Always check the Supabase `error` object after queries.
- Throw errors from data functions. Let the caller decide how to handle them.
- Never swallow errors silently.

```ts
const { data, error } = await supabase.from("table").select();
if (error) throw error;
```

<!-- Source: docs/conventions/testing-vitest.md -->

### Testing

#### Testing Tiers

| Change Type                                      | Testing Approach      | When                                                           |
| ------------------------------------------------ | --------------------- | -------------------------------------------------------------- |
| Edge function logic, query functions, validators | **Strict TDD**        | Always — write one failing test, make it pass, repeat          |
| SQL migrations                                   | **Verification only** | Run `npx supabase db reset` — confirm migrations apply cleanly |
| RLS policies                                     | **Integration test**  | Test with authenticated client against local Supabase          |
| Config, type definitions, setup files            | **No tests needed**   | Skip — no behavioral logic to verify                           |

#### Strict TDD Protocol

For edge function handlers, query functions, data validation, and utility logic:

1. Write ONE failing test for the smallest next behavior.
2. Run it. Confirm it fails and the failure message matches your intent.
3. Write the minimum code to make that single test pass.
4. Run all tests. Confirm everything is green.
5. Refactor if needed, keeping tests green.
6. Repeat from step 1 for the next behavior.

**One test at a time.** Writing a batch of tests then implementing all at once defeats TDD's design benefit.

#### Unit Tests (Vitest)

- Test files: `*.test.ts`, colocated with source or in `__tests__/`
- Test query functions by mocking the Supabase client.
- Test edge function logic by extracting handlers and testing them in isolation.
- Verify migration correctness by running `npx supabase db reset` (not unit tests).

```ts
describe("getItems", () => {
  it("applies status filter when provided", async () => {
    const supabase = createMockClient();
    await getItems(supabase, { status: "active" });
    expect(supabase.from).toHaveBeenCalledWith("items");
  });
});
```

#### Dev Server for Testing

Supabase local dev (`npx supabase start`) must be running for integration tests and migration verification. Agents should check if it's already running before starting:

```bash
npx supabase status  # Check if already running
npx supabase start   # Start if not running (runs in background)
```

### File Organization

<!-- Customize for your project structure -->

| What             | Where         |
| ---------------- | ------------- |
| Migrations       | `migrations/` |
| Edge functions   | `functions/`  |
| Type definitions | `types/`      |
| Query functions  | `queries/`    |
| Seed data        | `seed/`       |
