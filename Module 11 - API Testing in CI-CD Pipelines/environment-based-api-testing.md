# ✅ Lesson 02 — Environment-Based API Testing

Module: 11 — API Testing in CI-CD Pipelines

# 🎯 Lesson Objective

You will understand:

- Testing against Dev, Staging, and Prod
- Using `.env` files and `dotenv`
- Dynamic configuration in `playwright.config.ts`

# 📝 Text Mode (Full Explanation)

The Challenge

You want to run the same tests against `https://dev-testamplify.com` and `https://staging-testamplify.com`.

The Solution

1.  **Install dotenv**: `npm install dotenv`
2.  **Create .env files**: `.env.staging`, `.env.prod`.
3.  **Config**:

```typescript
// playwright.config.ts
import dotenv from 'dotenv';
dotenv.config();

use: {
  baseURL: process.env.BASE_URL,
}
```

4.  **Execution**:
    `BASE_URL=https://staging-api.com npx playwright test`

# 🧪 Mini Code Challenge

Write a command to run tests using a specific environment file.
`ENV=staging npx playwright test` (Requires logic to load `.env.staging`).

# 📝 Assignment

Configure your framework to switch credentials based on the environment.
- Dev: `admin / devpass`
- Staging: `admin / stagingpass`

# ❓ Quick Quiz

- Should `.env` files be in Git? (No, add to `.gitignore`).
- How do you verify which environment ran in the report? (Log `process.env.BASE_URL`).
- What happens if `BASE_URL` is undefined? (Test fails or hits default).

# 🤖 AI Tutor Prompts

"Show me how to manage multiple environment configurations in Playwright."

# 💡 Lightbulb Reflection

Never run destructive API tests (DELETE) against Production unless you are absolutely sure of your data scoping!

# 🎯 Interview Prep

"How do you handle testing against different environments in your pipeline?"

# 🔗 Official References

- https://playwright.dev/docs/test-parameterize#env-variables
