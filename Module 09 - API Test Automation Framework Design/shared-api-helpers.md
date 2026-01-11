# ✅ Lesson 02 — Shared API Helpers

Module: 09 — API Test Automation Framework Design

# 🎯 Lesson Objective

You will understand:

- Creating reusable helper functions
- Custom Fixtures for API Services
- Centralizing Auth logic

# 📝 Text Mode (Full Explanation)

Custom Fixtures

Instead of instantiating `new UserService(request)` in every test, use fixtures!

```typescript
// fixtures.ts
import { test as base } from '@playwright/test';
import { UserService } from './UserService';

type MyFixtures = {
  userAPI: UserService;
};

export const test = base.extend<MyFixtures>({
  userAPI: async ({ request }, use) => {
    await use(new UserService(request));
  },
});
```

Usage

```typescript
import { test } from './fixtures';

test('Get Users', async ({ userAPI }) => {
  await userAPI.getAll();
});
```

# 🧪 Mini Code Challenge

Create a helper function `generateRandomUser()` that returns an object with a random name and email.
Use it in a test.

# 📝 Assignment

Implement a global `authenticate()` helper that:
1. Hits the `/login` endpoint.
2. Returns the token.
3. Can be called in `beforeAll` or fixtures.

# ❓ Quick Quiz

- What is the benefit of extending the `test` object? (Dependency Injection).
- Can fixtures depend on other fixtures? (Yes).
- How do you share a token across all tests in a file? (`test.use()` or `beforeAll`).

# 🤖 AI Tutor Prompts

"Show me how to create a custom fixture for an authenticated API request context."

# 💡 Lightbulb Reflection

Fixtures are Playwright's superpower. They handle setup and teardown automatically, keeping tests clean.

# 🎯 Interview Prep

"What is Dependency Injection and how does Playwright use it?"

# 🔗 Official References

- https://playwright.dev/docs/test-fixtures
