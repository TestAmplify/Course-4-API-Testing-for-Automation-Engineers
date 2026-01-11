# ✅ Lesson 02 — Token-Based Authentication (JWT)

Module: 04 — API Authentication & Authorization

# 🎯 Lesson Objective

You will understand:

- What a JWT (JSON Web Token) is
- The structure of a JWT (Header, Payload, Signature)
- How to use JWTs in Playwright tests
- Decoding vs Verifying a JWT

# 📝 Text Mode (Full Explanation)

What is JWT?

- A compact, URL-safe means of representing claims to be transferred between two parties.
- Commonly used for **Authorization** (Bearer <token>).

Structure: `aaaaa.bbbbb.ccccc`

1.  **Header**: Algorithm & Token Type (Base64Url encoded).
2.  **Payload**: Data (Claims) like user ID, expiration, roles (Base64Url encoded). **Readable by anyone!**
3.  **Signature**: Verify that the sender is who it says it is and to ensure the message wasn't changed along the way.

Usage in Playwright

```typescript
const response = await request.get('https://api.example.com/protected', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});
```

# 🧪 Mini Code Challenge

Go to [jwt.io](https://jwt.io/).
- Paste a sample token (or use the default).
- Change the "sub" (subject) in the Payload.
- Watch the Signature change.
- Realize that if you change the payload without the secret key, the signature becomes invalid.

# 📝 Assignment

Write a Playwright step (pseudocode) that:
1. POSTs to `/login` with username/password.
2. Extracts the `token` from the response JSON.
3. Uses that `token` in a subsequent GET request.

# ❓ Quick Quiz

- Can you hide a password in the JWT Payload? (NO! It's just Base64 encoded, not encrypted).
- What happens if the JWT expires?
- What component of the JWT prevents tampering?

# 🤖 AI Tutor Prompts

"How does a server validate a JWT without checking the database?"

# 💡 Lightbulb Reflection

Since JWTs are self-contained, the server doesn't need to look up the user in the DB for every request. This improves performance (Stateless).

# 🎯 Interview Prep

"Walk me through the flow of JWT authentication."

# 🔗 Official References

- https://jwt.io/introduction
- https://playwright.dev/docs/api-testing#sending-api-requests
