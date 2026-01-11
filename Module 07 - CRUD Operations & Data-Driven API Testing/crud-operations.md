# ✅ Lesson 01 — CRUD Operations

Module: 07 — CRUD Operations & Data-Driven API Testing

# 🎯 Lesson Objective

You will understand:

- How to implement a full CRUD lifecycle test in Playwright
- Managing data dependencies (ID from Create used in Update/Delete)
- Best practices for test isolation

# 📝 Text Mode (Full Explanation)

The CRUD Lifecycle

A robust API test often follows this pattern:
1.  **Create**: POST a new resource. Save the ID.
2.  **Read**: GET the resource by ID. Verify details.
3.  **Update**: PUT/PATCH the resource. Verify change.
4.  **Delete**: DELETE the resource.
5.  **Verify**: GET the resource again. Expect 404.

Example Flow

```typescript
test('CRUD User', async ({ request }) => {
  // 1. Create
  const createResp = await request.post('/users', { data: { name: 'Test' } });
  const userId = (await createResp.json()).id;

  // 2. Read
  const readResp = await request.get(`/users/${userId}`);
  expect(readResp.ok()).toBeTruthy();

  // 3. Update
  await request.put(`/users/${userId}`, { data: { name: 'Updated' } });

  // 4. Delete
  await request.delete(`/users/${userId}`);

  // 5. Verify
  const verifyResp = await request.get(`/users/${userId}`);
  expect(verifyResp.status()).toBe(404);
});
```

# 🧪 Mini Code Challenge

Write the assertion logic for step 3 (Update):
- How do you verify the name actually changed to 'Updated'? (Hint: Perform another GET or check the PUT response body).

# 📝 Assignment

Implement a CRUD test for a "Todo Item" resource:
- POST /todos
- GET /todos/:id
- PATCH /todos/:id (mark as done)
- DELETE /todos/:id

# ❓ Quick Quiz

- Why do we perform Step 5 (Verify Delete)?
- If the Create step fails, should the test continue?
- How do you handle cleanup if the test fails at Step 3? (After hooks).

# 🤖 AI Tutor Prompts

"Generate a Playwright test for a standard CRUD cycle on a /products endpoint."

# 💡 Lightbulb Reflection

Self-cleaning tests (that delete what they create) are the gold standard for shared environments.

# 🎯 Interview Prep

"How do you ensure your API tests don't pollute the database?"

# 🔗 Official References

- https://playwright.dev/docs/api-testing
