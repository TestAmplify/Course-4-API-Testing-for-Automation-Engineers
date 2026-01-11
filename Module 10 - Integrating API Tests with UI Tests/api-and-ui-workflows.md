# ✅ Lesson 02 — API and UI Workflows

Module: 10 — Integrating API Tests with UI Tests

# 🎯 Lesson Objective

You will understand:

- Hybrid testing (Frontend + Backend validation)
- Verifying UI actions via API
- Verifying API side-effects via UI

# 📝 Text Mode (Full Explanation)

Two-Way Verification

1.  **UI Action -> API Check**:
    - Click "Buy" in UI.
    - Check `GET /orders` via API to ensure order is processed.
    - *Benefit*: Confirms backend processing without relying on UI success message.

2.  **API Action -> UI Check**:
    - Change user role to "Admin" via API.
    - Refresh Page.
    - Verify "Admin Settings" button appears.
    - *Benefit*: Tests frontend responsiveness to data changes.

# 🧪 Mini Code Challenge

Scenario:
- UI: Click "Delete" on a user.
- API: Call `GET /users/:id`.
- Assert: API returns 404.

# 📝 Assignment

Write a hybrid test:
1. API: Create a product with price $100.
2. UI: Go to product page.
3. UI: Assert price displays "$100".
4. API: Update price to $200.
5. UI: Reload page.
6. UI: Assert price displays "$200".

# ❓ Quick Quiz

- Is this considered an End-to-End test? (Yes).
- Why verify via API instead of just checking the UI success toast? (To ensure data persistence).
- Can you use `page.request` to make API calls? (Yes).

# 🤖 AI Tutor Prompts

"Give examples of hybrid UI/API tests for a social media app."

# 💡 Lightbulb Reflection

Hybrid tests give you the highest confidence. You know the UI works AND the data is correct.

# 🎯 Interview Prep

"How do you verify that a database transaction occurred after a UI action?" (Using API is a proxy for DB).

# 🔗 Official References

- https://playwright.dev/docs/api-testing
