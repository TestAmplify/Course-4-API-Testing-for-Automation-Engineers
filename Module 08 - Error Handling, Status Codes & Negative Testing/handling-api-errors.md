# ✅ Lesson 02 — Handling API Errors

Module: 08 — Error Handling, Status Codes & Negative Testing

# 🎯 Lesson Objective

You will understand:

- How to handle unexpected API failures in tests
- Debugging failed API tests in Playwright
- Using `try...catch` blocks (and when to avoid them)

# 📝 Text Mode (Full Explanation)

Debugging

When an API test fails:
1.  **Check the Trace Viewer**: It shows the full Request and Response (Headers, Body).
2.  **Console Logs**: `console.log(await response.json())` inside the test.
3.  **UI Mode**: Run with `--ui` to inspect network calls.

Handling Failures

Sometimes you *expect* a failure, but sometimes the network just flakes.
Playwright has built-in retries, but for API logic, you rely on assertions.

Don't use `try...catch` for assertions! Let the test fail so the runner captures the error.
Only use `try...catch` if you are doing setup/teardown logic that might fail non-critically.

# 🧪 Mini Code Challenge

Write a snippet that prints the response body ONLY if the status is not 200.

```typescript
if (!response.ok()) {
  console.log(await response.text());
}
expect(response.ok()).toBeTruthy();
```

# 📝 Assignment

Intentionally break a test (change expected status 200 to 201).
Run it with `--trace on`.
Open the trace and find the API response body.

# ❓ Quick Quiz

- Where can you see the full JSON response of a failed test in CI? (Trace Viewer).
- Does `response.body()` throw an error if the response is empty?
- What CLI flag opens the Playwright Inspector? (`--debug`).

# 🤖 AI Tutor Prompts

"Explain how to debug a 500 Internal Server Error using Playwright Trace Viewer."

# 💡 Lightbulb Reflection

Good error messages in tests save hours of debugging. Instead of `expect(status).toBe(200)`, try to include the response body in the failure message if possible.

# 🎯 Interview Prep

"Describe a difficult API bug you tracked down and how you found it."

# 🔗 Official References

- https://playwright.dev/docs/trace-viewer
- https://playwright.dev/docs/debug
