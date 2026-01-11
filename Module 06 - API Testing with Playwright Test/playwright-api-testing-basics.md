# ✅ Lesson 01 — Playwright API Testing Basics

Module: 06 — API Testing with Playwright Test

# 🎯 Lesson Objective

You will understand:

- How Playwright acts as an HTTP Client (like Axios or Postman)
- Setting up the `playwright.config.ts` for API testing
- The `baseURL` configuration
- Running API tests via CLI

# 📝 Text Mode (Full Explanation)

Config Setup

In `playwright.config.ts`:
```typescript
use: {
  baseURL: 'https://api.example.com',
  extraHTTPHeaders: {
    'Accept': 'application/json',
  },
}
```

Writing the Test

```typescript
import { test, expect } from '@playwright/test';

test('API Health Check', async ({ request }) => {
  const response = await request.get('/health');
  expect(response.ok()).toBeTruthy();
});
```

Running Tests

`npx playwright test tests/api/ --project=api`

# 🧪 Mini Code Challenge

Modify your `playwright.config.ts` (mentally or in scratchpad):
- Set a `baseURL` for a local server (`http://localhost:3000`).
- Add a header `environment: 'staging'`.

# 📝 Assignment

Create a new folder `tests/api`.
Add a test file `health.spec.ts`.
Write a test that hits your `baseURL` and checks for a 200 OK.

# ❓ Quick Quiz

- Why set `baseURL` in config instead of hardcoding it in tests?
- Does Playwright API testing require a browser launch? (No, it's headless and fast).
- Can you mix API and UI tests in the same run?

# 🤖 AI Tutor Prompts

"Compare Playwright API testing performance vs Cypress API testing."

# 💡 Lightbulb Reflection

Since Playwright runs on Node.js, these API requests happen directly from your machine/CI agent to the server, bypassing the browser overhead entirely.

# 🎯 Interview Prep

"Why use Playwright for API testing if we already have Postman?" (Integration, single language for UI/API, CI pipeline simplicity).

# 🔗 Official References

- https://playwright.dev/docs/test-configuration
- https://playwright.dev/docs/api-testing
