# ✅ Lesson 01 — HTTP Methods: GET, POST, PUT, DELETE

Module: 02 — HTTP Fundamentals for Automation Engineers

# 🎯 Lesson Objective

You will understand:

- The standard HTTP verbs and their distinct purposes
- The concept of CRUD (Create, Read, Update, Delete)
- Idempotency and safety in HTTP methods

# 📝 Text Mode (Full Explanation)

Core Methods (CRUD)

1.  **GET (Read)**
    -   Retrieves data from a server.
    -   Safe: Should not change server state.
    -   Idempotent: Multiple requests have the same effect as one.
    -   *Example: Get user profile.*

2.  **POST (Create)**
    -   Sends data to the server to create a new resource.
    -   Not Idempotent: Multiple requests create multiple resources.
    -   *Example: Create a new user.*

3.  **PUT (Update/Replace)**
    -   Updates an existing resource or creates it if it doesn't exist. Replaces the *entire* resource.
    -   Idempotent.
    -   *Example: Update full address.*

4.  **PATCH (Partial Update)**
    -   Partially updates a resource. Only sends fields that changed.
    -   Not strictly Idempotent (depends on implementation).
    -   *Example: Update just the zip code.*

5.  **DELETE (Delete)**
    -   Removes a resource.
    -   Idempotent.
    -   *Example: Delete account.*

# 🧪 Mini Code Challenge

Using a tool like Postman or `curl` (or just writing pseudocode):
- Construct a GET request to `/users/1`
- Construct a POST request to `/users` with a JSON body `{"name": "Alice"}`
- Construct a DELETE request to `/users/1`

# 📝 Assignment

Map these actions to HTTP methods:
1. Searching for a product.
2. Adding an item to the cart.
3. Changing the quantity of an item in the cart.
4. Removing an item from the cart.

# ❓ Quick Quiz

- What is the difference between PUT and PATCH?
- Is POST idempotent? Why or why not?
- Which method is used to retrieve data?

# 🤖 AI Tutor Prompts

"Explain HTTP Idempotency with a real-world example like an elevator button."

# 💡 Lightbulb Reflection

Why is it important for a GET request NOT to modify data? (Hint: Think about web crawlers or browser pre-fetching).

# 🎯 Interview Prep

"When would you use PUT vs POST?"

# 🔗 Official References

- https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods
- https://playwright.dev/docs/api-testing
