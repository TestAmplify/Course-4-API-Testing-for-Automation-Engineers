# ✅ Lesson 02 — HTTP Status Codes

Module: 02 — HTTP Fundamentals for Automation Engineers

# 🎯 Lesson Objective

You will understand:

- The five classes of HTTP status codes
- Common codes encountered in testing (200, 201, 400, 401, 403, 404, 500)
- How to assert on status codes in tests

# 📝 Text Mode (Full Explanation)

Status Code Classes

- **1xx (Informational)**: Request received, continuing process.
- **2xx (Success)**: The action was successfully received, understood, and accepted.
    - `200 OK`: Standard success.
    - `201 Created`: Resource created successfully (common after POST).
    - `204 No Content`: Success but no body returned (common after DELETE).
- **3xx (Redirection)**: Further action needs to be taken.
    - `301 Moved Permanently`
    - `302 Found` (Temporary Redirect)
- **4xx (Client Error)**: The request contains bad syntax or cannot be fulfilled.
    - `400 Bad Request`: Invalid input.
    - `401 Unauthorized`: Authentication required/failed.
    - `403 Forbidden`: Authenticated but not allowed.
    - `404 Not Found`: Resource doesn't exist.
- **5xx (Server Error)**: The server failed to fulfill an apparently valid request.
    - `500 Internal Server Error`: Generic server failure.
    - `503 Service Unavailable`: Server overloaded or down.

# 🧪 Mini Code Challenge

Write down the expected status code for:
1. Successfully logging in.
2. Trying to access an admin page as a guest.
3. Trying to delete a user that doesn't exist.
4. Sending a JSON with a missing required field.

# 📝 Assignment

Create a "Cheat Sheet" of the top 10 status codes you expect to see in your application and what they mean in your specific context.

# ❓ Quick Quiz

- What is the difference between 401 and 403?
- What code does a server return if it crashes while processing your request?
- What code usually accompanies a successful POST request?

# 🤖 AI Tutor Prompts

"Generate a rhyme to help remember the 5 classes of HTTP status codes."

# 💡 Lightbulb Reflection

Why is it dangerous for an API to return `200 OK` even when an error occurred internally? (This is a common anti-pattern).

# 🎯 Interview Prep

"What does a 404 error mean, and is it always a bug?"

# 🔗 Official References

- https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
- https://http.cat/ (Fun reference)
