# ✅ Lesson 02 — Building the API Automation Suite

Module: 12 — Capstone Project: Build a Playwright API Automation Suite

# 🎯 Lesson Objective

You will understand:

- Step-by-step implementation guide
- Refactoring from simple tests to framework
- Final review checklist

# 📝 Text Mode (Full Explanation)

Phase 1: Setup

- `npm init playwright@latest`
- Configure `playwright.config.ts` (baseURL, trace).

Phase 2: The First Test

- Write a simple `login.spec.ts`.
- Verify token generation.

Phase 3: Abstraction

- Create `AuthService.ts`.
- Move login logic there.
- Create `BookingService.ts`.

Phase 4: Expansion

- Add `createBooking`, `getBooking`, `deleteBooking`.
- Link them in a `booking.spec.ts` test.

Phase 5: Polish

- Add `faker` for random names.
- Add negative tests.
- Set up CI.

# 🧪 Mini Code Challenge

Refactor your `createBooking` test to use a dynamic date (today + 5 days) instead of a hardcoded string.

# 📝 Assignment

Complete the project!
Run `npx playwright test`.
Open the report.
Take a screenshot of the all-green dashboard.

# ❓ Quick Quiz

- Did you handle the cleanup (Delete created bookings)?
- Did you use environment variables for the URL?
- Is your code DRY (Don't Repeat Yourself)?

# 🤖 AI Tutor Prompts

"Review this Playwright API test code for best practices."

# 💡 Lightbulb Reflection

Congratulations! You have built a scalable, modern API testing framework. This skill is highly in demand.

# 🎯 Interview Prep

"What was the biggest challenge you faced building this framework?" (e.g., Handling token expiration, parallel execution data collisions).

# 🔗 Official References

- https://playwright.dev/docs/best-practices
