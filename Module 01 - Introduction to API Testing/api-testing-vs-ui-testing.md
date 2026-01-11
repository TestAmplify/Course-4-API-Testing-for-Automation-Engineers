# ✅ Lesson 02 — API Testing vs UI Testing

Module: 01 — Introduction to API Testing

# 🎯 Lesson Objective

You will understand:

- The key differences in execution speed and reliability
- The Test Pyramid concept
- When to use API testing vs UI testing
- How they complement each other

# 📝 Text Mode (Full Explanation)

The Test Pyramid

- **UI Tests (Top)**: Slow, expensive to maintain, brittle. Should be the smallest number.
- **Service/API Tests (Middle)**: Faster, reliable, test business logic. Should be the bulk of functional automation.
- **Unit Tests (Bottom)**: Fastest, isolated. Largest number.

Comparison

| Feature | API Testing | UI Testing |
| :--- | :--- | :--- |
| **Interface** | Code/Message Layer | Graphical User Interface |
| **Speed** | Very Fast | Slow |
| **Stability** | High (Contract-based) | Low (Element-based) |
| **Feedback** | Immediate | Delayed |
| **Maintenance** | Low | High |

Strategy

- Use **API Tests** to verify core business logic, data processing, and edge cases.
- Use **UI Tests** to verify end-to-end user flows, visual elements, and user experience.

# 🧪 Mini Code Challenge

Imagine a login feature:
1. List 3 scenarios you would test at the API level (e.g., valid creds, locked account, invalid password).
2. List 1 scenario you would test ONLY at the UI level (e.g., "Login" button color or tab order).

# 📝 Assignment

Draft a testing strategy for a "Shopping Cart" feature:
- Identify 3 API tests (e.g., Add item, Remove item, Calculate total).
- Identify 2 UI tests (e.g., Cart icon updates, Animation works).

# ❓ Quick Quiz

- Which is faster to execute: 100 API tests or 10 UI tests?
- If a button is misaligned, will an API test catch it?
- Why are UI tests considered "brittle"?

# 🤖 AI Tutor Prompts

"Create a table comparing API testing and UI testing pros and cons."

# 💡 Lightbulb Reflection

Are there tests in your current suite that are flaky UI tests which could be rewritten as stable API tests?

# 🎯 Interview Prep

"If you have limited time to automate a new feature, would you start with API or UI tests? Why?"

# 🔗 Official References

- https://martinfowler.com/articles/practical-test-pyramid.html
- https://playwright.dev/docs/test-api-testing
