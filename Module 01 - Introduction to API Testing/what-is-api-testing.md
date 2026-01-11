# ✅ Lesson 01 — What Is API Testing

Module: 01 — Introduction to API Testing

# 🎯 Lesson Objective

You will understand:

- The definition and purpose of Application Programming Interfaces (APIs)
- How API testing fits into the software testing lifecycle
- The "Shift-Left" testing philosophy
- The distinction between API testing and Unit/UI testing

# 📝 Text Mode (Full Explanation)

Overview

- API (Application Programming Interface) is the messenger that takes requests and tells a system what you want to do and then returns the response back to you.
- API Testing involves testing the application programming interfaces directly and as part of integration testing to determine if they meet expectations for functionality, reliability, performance, and security.
- Unlike UI testing, API testing is performed at the message layer without a GUI.

Why API Testing?

- **Early Testing**: APIs are often ready before the UI, allowing testing to start earlier (Shift-Left).
- **Speed**: API tests are significantly faster than UI tests (seconds vs minutes).
- **Stability**: API tests are less brittle than UI tests because they don't depend on UI elements that change frequently.
- **Coverage**: You can test logic paths, error handling, and security flaws that are hard to reach via UI.

Types of API Testing

- **Functional Testing**: Does it do what it's supposed to?
- **Load Testing**: Can it handle the traffic?
- **Security Testing**: Is the data safe?
- **Reliability Testing**: Can it consistently perform?

# 🧪 Mini Code Challenge

Using your browser's DevTools (Network tab):
1. Go to a website (e.g., github.com).
2. Perform an action (like search).
3. Identify one API request in the Network tab.
4. Note the Request URL, Method (GET/POST), and Status Code.

# 📝 Assignment

Write:

"A brief explanation (3-4 sentences) of why a team might choose to automate 500 API tests but only 50 UI tests."

# ❓ Quick Quiz

- What does API stand for?
- Name two advantages of API testing over UI testing.
- Which layer of the Testing Pyramid does API testing belong to?

# 🤖 AI Tutor Prompts

"Explain the concept of an API using the restaurant analogy (Menu, Waiter, Kitchen)."

# 💡 Lightbulb Reflection

Think about a bug you found in the UI recently. Could that bug have been caught earlier and faster with an API test?

# 🎯 Interview Prep

"What is the difference between API testing and Unit testing?"

# 🔗 Official References

- https://playwright.dev/docs/api-testing
- https://testautomationuniversity.applitools.com/
