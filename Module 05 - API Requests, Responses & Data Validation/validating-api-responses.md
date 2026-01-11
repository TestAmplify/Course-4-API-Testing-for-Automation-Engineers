# ✅ Lesson 02 — Validating API Responses

Module: 05 — API Requests, Responses & Data Validation

# 🎯 Lesson Objective

You will understand:

- How to parse JSON responses
- Asserting on Status Codes, Headers, and Body
- Validating data types and specific values
- Soft assertions vs Hard assertions

# 📝 Text Mode (Full Explanation)

Parsing JSON

```typescript
const response = await request.get('/users/1');
const responseBody = await response.json();
```

Common Assertions

1.  **Status**: `expect(response.status()).toBe(200);`
2.  **OK Check**: `expect(response.ok()).toBeTruthy();` (200-299)
3.  **Body Value**: `expect(responseBody.data.first_name).toBe('George');`
4.  **Data Type**: `expect(typeof responseBody.id).toBe('number');`
5.  **Array Length**: `expect(responseBody.items).toHaveLength(10);`
6.  **Object Containment**: `expect(responseBody).toEqual(expect.objectContaining({ name: 'John' }));`

# 🧪 Mini Code Challenge

Given this response:
`{ "user": { "id": 5, "active": true, "roles": ["admin"] } }`

Write assertions for:
- `active` is true
- `roles` contains 'admin'
- `id` is greater than 0

# 📝 Assignment

Refactor a test to use `expect.soft()`.
- Why might you use soft assertions when checking multiple fields in a large JSON response?

# ❓ Quick Quiz

- What is the difference between `response.body()` and `response.json()`? (Buffer vs Object).
- How do you check if an array is empty?
- Can you use standard Jest/Playwright matchers like `toContain` on API responses?

# 🤖 AI Tutor Prompts

"Explain how to use JSON Schema validation in Playwright tests."

# 💡 Lightbulb Reflection

Validating the *structure* (schema) is often as important as validating the *values*. If "age" comes back as a string "25" instead of number 25, it could break the UI.

# 🎯 Interview Prep

"How do you validate a dynamic API response where the ID changes every time?"

# 🔗 Official References

- https://playwright.dev/docs/test-assertions
- https://jestjs.io/docs/expect (Playwright uses Jest-like expect)
