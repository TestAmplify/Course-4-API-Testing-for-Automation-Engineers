# ✅ Lesson 01 — Negative API Testing

Module: 08 — Error Handling, Status Codes & Negative Testing

# 🎯 Lesson Objective

You will understand:

- The importance of "Sad Path" testing
- Common negative scenarios (Invalid types, Missing fields, Boundary values)
- Security testing basics (SQL Injection, XSS inputs)

# 📝 Text Mode (Full Explanation)

Positive vs Negative

- **Positive**: "If I do X correctly, I get Y."
- **Negative**: "If I do X incorrectly, the system handles it gracefully (doesn't crash) and tells me why."

Scenarios to Test

1.  **Missing Required Fields**: Send `{}` instead of `{ name: "foo" }`. Expect 400.
2.  **Invalid Data Types**: Send `"age": "twenty"` instead of `20`. Expect 400.
3.  **Boundary Analysis**: Send `age: -1` or `age: 9999`.
4.  **Auth Failures**: Send expired token. Expect 401.
5.  **Not Found**: Request ID `999999`. Expect 404.

# 🧪 Mini Code Challenge

Write a negative test case for a Password field:
- Test: Password too short (< 8 chars).
- Test: Password missing special characters.
- Test: Password is empty string.

# 📝 Assignment

Pick an endpoint. Write 5 negative tests for it.
Ensure you assert not just the Status Code (400), but also the **Error Message** in the body (e.g., `"Password must be at least 8 characters"`).

# ❓ Quick Quiz

- Why is it insufficient to just check for 400 Bad Request? (You need to know *why* it was bad).
- What status code should return if I try to access another user's data? (403 Forbidden).
- Is 500 Internal Server Error ever a valid result for a negative test? (No, the server should handle exceptions).

# 🤖 AI Tutor Prompts

"List 10 negative test scenarios for a credit card payment endpoint."

# 💡 Lightbulb Reflection

Negative tests are where you catch the most critical bugs and security vulnerabilities. Developers often focus on the "Happy Path".

# 🎯 Interview Prep

"How do you approach testing an API endpoint for robustness?"

# 🔗 Official References

- https://playwright.dev/docs/api-testing
