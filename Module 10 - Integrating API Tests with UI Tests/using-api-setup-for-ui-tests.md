# ✅ Lesson 01 — Using API Setup for UI Tests

Module: 10 — Integrating API Tests with UI Tests

# 🎯 Lesson Objective

You will understand:

- The concept of "Seeding Data" via API
- Bypassing UI Login using API
- Speeding up UI tests by 10x

# 📝 Text Mode (Full Explanation)

The Problem

UI tests are slow. Logging in via UI takes 5 seconds. Creating a product via UI takes 10 seconds.
If you have 100 tests, that's 25 minutes of just setup time.

The Solution

Use API requests in `beforeEach` to set up the state.

1.  **API Login**: Send POST to `/login`, get cookie/token, inject into Browser Context.
2.  **API Seeding**: Send POST to `/products`, get ID, navigate directly to `/products/:id` in UI.

Example: API Login

```typescript
test.beforeEach(async ({ page, request }) => {
  // Login via API
  await request.post('/api/login', { data: creds });
  // Set storage/cookies if needed, or if the backend sets HttpOnly cookies, 
  // the request context shares cookie jar with browser context if configured.
  await page.context().addCookies([...]);
});
```

# 🧪 Mini Code Challenge

Write a flow:
1. API: Create a new "Todo Item".
2. UI: `page.goto('/todos')`.
3. UI: Assert the new item is visible.

# 📝 Assignment

Refactor an existing UI test that creates a user via a form.
Change it to create the user via API, then log in via UI (or API).
Measure the time difference.

# ❓ Quick Quiz

- Does `request` context share cookies with `page` context automatically? (Yes, inside a test).
- Why is API setup more reliable than UI setup? (No flaky elements/animations).
- What is "Test State Management"?

# 🤖 AI Tutor Prompts

"Explain how to bypass the login screen in Playwright using session storage."

# 💡 Lightbulb Reflection

"Test the app, not the setup." You don't need to test the Login form 500 times. Test it once, then bypass it.

# 🎯 Interview Prep

"How do you speed up a slow test suite without parallelization?"

# 🔗 Official References

- https://playwright.dev/docs/auth
- https://playwright.dev/docs/test-auth
