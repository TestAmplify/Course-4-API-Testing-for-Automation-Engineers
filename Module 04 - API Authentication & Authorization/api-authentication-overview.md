# ✅ Lesson 01 — API Authentication Overview

Module: 04 — API Authentication & Authorization

# 🎯 Lesson Objective

You will understand:

- The difference between Authentication (Who are you?) and Authorization (What can you do?)
- Common Auth types: Basic Auth, API Keys, Bearer Tokens, OAuth 2.0
- Security risks in API testing

# 📝 Text Mode (Full Explanation)

Authentication vs Authorization

- **Authentication (AuthN)**: Identity verification. "I am Anthony."
- **Authorization (AuthZ)**: Permissions. "Anthony is allowed to delete posts."

Common Mechanisms

1.  **Basic Auth**: Base64 encoded `username:password` in header. (Old, less secure without HTTPS).
2.  **API Keys**: A long string usually sent in Header or Query Param. Identifies the project/client.
3.  **Bearer Tokens**: A security token (like a hotel key card) given after login. Sent in `Authorization` header.
4.  **OAuth 2.0**: The industry standard. Involves scopes, access tokens, and refresh tokens.

# 🧪 Mini Code Challenge

Scenario: You have an API Key `12345`.
- How would you likely send it in a header? `x-api-key: 12345`
- How might you send it in a query param? `?api_key=12345`

# 📝 Assignment

Research:
- Go to a public API doc (like GitHub, Stripe, or Twitter).
- Find out what authentication method they use.
- Write down the header name they require.

# ❓ Quick Quiz

- If I give you my API Key, is that Authentication or Authorization?
- Is Base64 encoding the same as encryption? (No!)
- What header is usually used for Bearer tokens?

# 🤖 AI Tutor Prompts

"Explain OAuth 2.0 using the 'Valet Key' car analogy."

# 💡 Lightbulb Reflection

Why is it bad practice to hardcode API keys or passwords in your test code? (Secrets management).

# 🎯 Interview Prep

"Explain the difference between Authentication and Authorization."

# 🔗 Official References

- https://swagger.io/docs/specification/authentication/
- https://playwright.dev/docs/auth
