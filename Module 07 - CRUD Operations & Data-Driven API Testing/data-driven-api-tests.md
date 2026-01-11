# ✅ Lesson 02 — Data-Driven API Tests

Module: 07 — CRUD Operations & Data-Driven API Testing

# 🎯 Lesson Objective

You will understand:

- The concept of Data-Driven Testing (DDT)
- How to iterate over a dataset to generate multiple tests
- Using JSON or CSV files as data sources

# 📝 Text Mode (Full Explanation)

Why DDT?

Instead of writing 5 separate tests for 5 different user roles, you write 1 test logic and loop it over 5 data entries.

Implementation

```typescript
const testData = [
  { role: 'admin', expectedStatus: 200 },
  { role: 'guest', expectedStatus: 401 },
  { role: 'banned', expectedStatus: 403 }
];

for (const data of testData) {
  test(`Login as ${data.role}`, async ({ request }) => {
    const response = await request.post('/login', {
      data: { role: data.role }
    });
    expect(response.status()).toBe(data.expectedStatus);
  });
}
```

# 🧪 Mini Code Challenge

Create a data array for testing a "Calculator API" (Add endpoint):
- `[{ a: 1, b: 2, expected: 3 }, { a: -1, b: 1, expected: 0 }, ...]`

# 📝 Assignment

Create a file `users.json` with 3 user objects.
Import this JSON in your spec file.
Loop through the users and verify that `GET /users/:id` returns 200 for each.

# ❓ Quick Quiz

- If one iteration fails, do the others run? (Yes, if using `test()` inside the loop).
- Can you use dynamic test titles? (Yes, using template literals).
- What is the benefit of externalizing data to a JSON file?

# 🤖 AI Tutor Prompts

"Show me how to read a CSV file in Node.js for data-driven Playwright tests."

# 💡 Lightbulb Reflection

Data-Driven tests dramatically increase coverage with minimal code duplication.

# 🎯 Interview Prep

"Explain how you would test a form with 50 different input combinations."

# 🔗 Official References

- https://playwright.dev/docs/test-parameterize
