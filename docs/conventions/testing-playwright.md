# Testing — Playwright

> **E2E tests are post-implementation, not TDD.** Write E2E tests after the feature works end-to-end. Do not write failing E2E tests before implementing features.

End-to-end and UI testing conventions.

## File Location & Naming

- E2E tests live in `e2e/` at the module root (e.g., `apps/web/e2e/`)
- Test files: `*.spec.ts`
- Name after the user flow: `login.spec.ts`, `checkout.spec.ts`

## Test Structure

```ts
import { test, expect } from "@playwright/test";

test.describe("Login flow", () => {
  test("redirects to dashboard after successful login", async ({ page }) => {
    await page.goto("/login");
    await page.getByTestId("email-input").fill("user@example.com");
    await page.getByTestId("password-input").fill("password123");
    await page.getByTestId("login-button").click();

    await expect(page).toHaveURL("/dashboard");
    await expect(page.getByTestId("welcome-message")).toBeVisible();
  });
});
```

## Selector Strategy

Prefer selectors in this order:

1. `data-testid` attributes (most stable)
2. Accessible roles: `page.getByRole("button", { name: "Submit" })`
3. Text content: `page.getByText("Welcome")`
4. CSS selectors (last resort)

Add `data-testid` to interactive elements and key UI landmarks:

```tsx
<button data-testid="submit-form">Submit</button>
```

## Page Objects

For complex pages, use page object patterns to reduce duplication:

```ts
class LoginPage {
  constructor(private page: Page) {}

  async goto() {
    await this.page.goto("/login");
  }

  async login(email: string, password: string) {
    await this.page.getByTestId("email-input").fill(email);
    await this.page.getByTestId("password-input").fill(password);
    await this.page.getByTestId("login-button").click();
  }
}
```

## Waiting & Assertions

- Never use hard `waitForTimeout` — use Playwright's built-in auto-waiting.
- Use `expect` with auto-retrying matchers:

```ts
// Good — auto-retries until condition is met or timeout
await expect(page.getByTestId("status")).toHaveText("Complete");
await expect(page.getByTestId("modal")).toBeVisible();

// Bad — brittle, may be flaky
await page.waitForTimeout(2000);
const text = await page.getByTestId("status").textContent();
expect(text).toBe("Complete");
```

## When to Write E2E vs Unit Tests

| Scenario                                 | Test Type                       |
| ---------------------------------------- | ------------------------------- |
| Business logic, data transforms          | Unit (Vitest)                   |
| Component behavior in isolation          | Unit (Vitest + Testing Library) |
| Multi-page user flows                    | E2E (Playwright)                |
| Auth flows (login, signup, logout)       | E2E (Playwright)                |
| Form submissions with server interaction | E2E (Playwright)                |
| Visual layout and responsiveness         | E2E (Playwright)                |

## Running E2E Tests

```bash
# Run all E2E tests
npx playwright test

# Run with UI mode (interactive debugging)
npx playwright test --ui

# Run a specific test file
npx playwright test e2e/login.spec.ts
```

Ensure the dev server is running before executing E2E tests. Playwright config should start it automatically via `webServer` config, or start it as a background task.
