# Supabase Conventions

Standards for Supabase projects. Copy relevant sections into module READMEs.

## Queries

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

## Auth

- Always use `getUser()` to validate against the auth server. Never use `getSession()` for auth validation.
- Server client: created per-request in middleware from cookies.
- Browser client: created on demand from environment credentials.

## Migrations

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

## Edge Functions

- One function per file in `supabase/functions/`.
- Use Deno's built-in `serve()` pattern.
- Validate request method and content type.
- Return proper HTTP status codes and JSON responses.
- Use the service role client only when bypassing RLS is intentional and documented.

## Error Handling

- Always check the Supabase `error` object after queries.
- Throw errors from data functions. Let the caller decide how to handle them.

```ts
const { data, error } = await supabase.from("table").select();
if (error) throw error;
```
