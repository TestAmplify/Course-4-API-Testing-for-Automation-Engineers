# ✅ Lesson 01 — Sending API Requests

Module: 05 — API Requests, Responses & Data Validation

# 🎯 Lesson Objective

You will understand:

- How to structure an API request in Playwright
- Using `APIRequestContext`
- Handling query parameters and request bodies
- Handling headers dynamically

# 📝 Text Mode (Full Explanation)

Playwright's `request` Fixture

- Playwright provides a built-in `request` fixture that manages the API context (cookies, storage).
- Methods: `request.get()`, `request.post()`, `request.put()`, `request.delete()`, `request.fetch()`.

Example: GET

```typescript
test('Get User', async ({ request }) => {
  const response = await request.get('/users/1');
  expect(response.ok()).toBeTruthy();
});
```

Example: POST with Data

```typescript
test('Create User', async ({ request }) => {
  const response = await request.post('/users', {
    data: {
      name: 'Anthony',
      job: 'QA Engineer'
    }
  });
  expect(response.status()).toBe(201);
});
```

# 🧪 Mini Code Challenge

Write a Playwright test snippet to:
- Send a GET request to `https://reqres.in/api/users`.
- Pass a query param `page=2`.
- Log the status code.

# 📝 Assignment

Create a test file `api-tests.spec.ts`:
- Import `test` and `expect`.
- Create a test block.
- Perform a POST request to a mock endpoint.
- Assert that the response status is 201.

# ❓ Quick Quiz

- What property do you use to send a JSON body in `request.post()`? (`data`)
- How do you set custom headers in a request? (`headers: { ... }`)
- Does `request.get()` throw an error if the status is 404? (No, you must assert).

# 🤖 AI Tutor Prompts

"Show me how to send form-data in a Playwright API request."

# 💡 Lightbulb Reflection

Playwright's API client automatically handles JSON serialization. You pass a JS object to `data`, and it sends it as JSON with the correct Content-Type.

# 🎯 Interview Prep

"How do you handle API calls in Playwright without using a browser?"

# 🔗 Official References

- https://playwright.dev/docs/api-testing
- https://playwright.dev/docs/test-api-testing
