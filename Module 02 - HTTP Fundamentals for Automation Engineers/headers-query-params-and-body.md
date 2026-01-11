# ✅ Lesson 03 — Headers, Query Params, and Body

Module: 02 — HTTP Fundamentals for Automation Engineers

# 🎯 Lesson Objective

You will understand:

- The anatomy of an HTTP Request and Response
- The purpose of Headers (Metadata)
- Query Parameters vs Path Parameters
- The Request Body (Payload)

# 📝 Text Mode (Full Explanation)

Headers

- Key-value pairs providing metadata.
- **Request Headers**: `Authorization`, `Content-Type`, `User-Agent`, `Accept`.
- **Response Headers**: `Date`, `Server`, `Content-Type`, `Set-Cookie`.

Parameters

- **Path Parameters**: Part of the URL path, identifies a specific resource.
    - `/users/123` -> `123` is the ID.
- **Query Parameters**: Key-values after the `?` in the URL, used for filtering/sorting.
    - `/users?role=admin&sort=desc`

Request Body

- Data sent with the request (mostly POST/PUT/PATCH).
- Usually in JSON format (`application/json`), but can be XML, Form Data, etc.

# 🧪 Mini Code Challenge

Construct a URL for:
- Resource: `products`
- ID: `55`
- Filter: `color` is `blue`
- Sort: `price` is `low-to-high`

Result: `/products/55?color=blue&sort=price_asc` (Example)

# 📝 Assignment

Inspect a request in DevTools on a shopping site.
- List 3 Request Headers.
- List any Query Parameters used.
- If you add an item to the cart, copy the Request Body JSON.

# ❓ Quick Quiz

- Where does the `Authorization` token usually go? (Header or Body?)
- Can a GET request have a Body? (Technically yes, but should it?)
- Which header tells the server we are sending JSON data?

# 🤖 AI Tutor Prompts

"Explain the difference between Path Params and Query Params with a library book analogy."

# 💡 Lightbulb Reflection

Why is `Content-Type: application/json` crucial? What happens if you send JSON but tell the server it's `text/plain`?

# 🎯 Interview Prep

"How do you pass authentication credentials in an API request?"

# 🔗 Official References

- https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers
- https://playwright.dev/docs/api-testing
