# ✅ Lesson 01 — API Test Framework Structure

Module: 09 — API Test Automation Framework Design

# 🎯 Lesson Objective

You will understand:

- Organizing tests, data, and helpers
- Separation of concerns
- The "Service Object" pattern (similar to Page Object)

# 📝 Text Mode (Full Explanation)

Recommended Structure

```
/tests
  /api
    users.spec.ts
    products.spec.ts
/lib
  /api
    RequestHelper.ts
    AuthHelper.ts
/data
  users.json
playwright.config.ts
.env
```

Service Object Pattern

Instead of calling `request.get('/users')` in every test, wrap it:

```typescript
// lib/api/UserService.ts
export class UserService {
  constructor(private request: APIRequestContext) {}

  async getAll() {
    return this.request.get('/users');
  }

  async create(user: User) {
    return this.request.post('/users', { data: user });
  }
}
```

# 🧪 Mini Code Challenge

Refactor this test line into a Service Object method:
`await request.delete('/orders/123');`
-> `await orderService.delete('123');`

# 📝 Assignment

Create a `BaseAPI` class that holds common logic like getting the baseURL or default headers.
Have your `UserService` extend `BaseAPI`.

# ❓ Quick Quiz

- Why use Service Objects? (Reusability, Readability, Maintenance).
- Where should you store static test data? (`/data` or `/fixtures`).
- Should you commit `.env` files? (No!).

# 🤖 AI Tutor Prompts

"Design a folder structure for a Playwright project containing both UI and API tests."

# 💡 Lightbulb Reflection

A well-structured framework is easy to navigate for a new joiner. "Everything has a place."

# 🎯 Interview Prep

"How do you organize your API tests in a large project?"

# 🔗 Official References

- https://playwright.dev/docs/pom (Apply POM concepts to API)
