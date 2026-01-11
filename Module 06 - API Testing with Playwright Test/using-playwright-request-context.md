# ✅ Lesson 02 — Using Playwright Request Context

Module: 06 — API Testing with Playwright Test

# 🎯 Lesson Objective

You will understand:

- The `APIRequestContext` object
- Manually creating contexts via `request.newContext()`
- Sharing state (cookies/auth) between requests
- Disposing of contexts

# 📝 Text Mode (Full Explanation)

The Default Context

The `request` fixture comes from the default context created by the test runner based on `playwright.config.ts`.

Manual Context Creation

Sometimes you need a separate context (e.g., testing as User A and User B in the same test).

```typescript
test('Chat between two users', async ({ playwright }) => {
  const userA = await playwright.request.newContext({ storageState: 'userA.json' });
  const userB = await playwright.request.newContext({ storageState: 'userB.json' });

  await userA.post('/messages', { data: { text: 'Hello' } });
  const response = await userB.get('/messages');
  // assert message received
});
```

Disposal

When creating manual contexts, you should typically `dispose()` them if they are long-lived or resource-heavy, though Playwright cleans up test-scoped resources.

# 🧪 Mini Code Challenge

Write a snippet to create a request context that ignores HTTPS errors (useful for self-signed certs in dev):
`ignoreHTTPSErrors: true`

# 📝 Assignment

Scenario: Admin creates a user, User logs in.
- Use the default `request` for Admin (configured with Admin Token).
- Create a `newContext()` for the User (empty auth) to verify login.

# ❓ Quick Quiz

- What fixture gives you access to `newContext()`? (`playwright.request`).
- Why would you need multiple contexts in one test?
- How do you load cookies into a request context? (`storageState` or `extraHTTPHeaders`).

# 🤖 AI Tutor Prompts

"Explain the difference between BrowserContext and APIRequestContext in Playwright."

# 💡 Lightbulb Reflection

This flexibility allows you to simulate complex scenarios like "Admin bans User while User is active" by driving two independent sessions simultaneously.

# 🎯 Interview Prep

"How do you handle testing an API with invalid SSL certificates in Playwright?"

# 🔗 Official References

- https://playwright.dev/docs/api/class-apirequestcontext
- https://playwright.dev/docs/test-parallel
