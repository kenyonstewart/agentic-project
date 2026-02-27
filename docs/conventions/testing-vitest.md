# Testing — Vitest

Unit and integration testing conventions for TypeScript modules.

## File Naming & Location

- Test files: `*.test.ts` or `*.test.tsx`
- Colocate with source files, or place in `__tests__/` directories
- Mirror the source file name: `user-queries.ts` → `user-queries.test.ts`

## Test Structure

```ts
describe("getUsers", () => {
  it("returns all active users for the org", async () => {
    // Arrange
    const supabase = createMockClient();

    // Act
    const result = await getUsers(supabase, { status: "active" });

    // Assert
    expect(result).toHaveLength(2);
    expect(result[0].status).toBe("active");
  });

  it("throws when the query fails", async () => {
    const supabase = createMockClient({ error: new Error("connection lost") });

    await expect(getUsers(supabase)).rejects.toThrow("connection lost");
  });
});
```

### Naming Conventions

- `describe` blocks: name the function or component under test
- `it` blocks: describe the expected behavior, not the implementation
  - Good: `it("returns null when user not found")`
  - Bad: `it("checks if data is null and returns")`

## What to Test

- Business logic and data transformations
- Custom hooks (with `@testing-library/react-hooks` or `renderHook`)
- Utility functions and helpers
- API/query functions (mock the client, test the logic)
- Error paths and edge cases

## What NOT to Test

- Framework internals (React rendering, router behavior)
- Styling and layout (use E2E or visual regression for this)
- Trivial getters/setters with no logic
- Third-party library behavior
- Type-only constructs

## Mocking

```ts
// Mock a module
vi.mock("@/lib/supabase", () => ({
  createClient: vi.fn(),
}));

// Mock a function
const fetchData = vi.fn().mockResolvedValue({ items: [] });

// Spy on a method
const spy = vi.spyOn(service, "validate");

// Reset between tests
afterEach(() => {
  vi.restoreAllMocks();
});
```

### Mocking Rules

- Mock at module boundaries (external services, databases), not internal functions.
- Prefer dependency injection over mocking where possible.
- Always restore mocks in `afterEach` to prevent test pollution.

## Async Testing

```ts
// Async/await (preferred)
it("fetches user data", async () => {
  const user = await getUser("123");
  expect(user.name).toBe("Alice");
});

// Testing rejections
it("rejects with not found", async () => {
  await expect(getUser("bad-id")).rejects.toThrow("not found");
});
```

## TDD Workflow

1. Write a failing test that describes the expected behavior
2. Run it — confirm it fails for the right reason
3. Write the minimum code to make it pass
4. Refactor while keeping tests green

TDD applies to: business logic, data transformations, API handlers, utilities.
TDD does not apply to: pure UI layout, config files, migrations, type definitions.
