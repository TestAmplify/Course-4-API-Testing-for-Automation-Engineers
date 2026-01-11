# ✅ Lesson 01 — Running API Tests in CI

Module: 11 — API Testing in CI-CD Pipelines

# 🎯 Lesson Objective

You will understand:

- Integrating Playwright API tests into GitHub Actions (or Jenkins/GitLab)
- Headless execution advantages
- generating and storing reports (HTML/Allure)

# 📝 Text Mode (Full Explanation)

CI Workflow

1.  **Install Deps**: `npm ci`
2.  **Install Browsers**: `npx playwright install` (Not strictly needed for pure API tests, but good for hybrid).
3.  **Run Tests**: `npx playwright test --project=api`
4.  **Upload Artifacts**: Store the `playwright-report` folder.

GitHub Actions Example

```yaml
name: API Tests
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npx playwright test --project=api
      - uses: actions/upload-artifact@v3
        if: always()
        with:
          name: report
          path: playwright-report/
```

# 🧪 Mini Code Challenge

How would you modify the command to run ONLY the API tests?
(Hint: Use projects or grep).
`npx playwright test --grep @api`

# 📝 Assignment

Set up a local GitHub Action (using `act` or just write the YAML) that runs your API suite on every Pull Request.

# ❓ Quick Quiz

- Do API tests need a display server (Xvfb) in CI? (No).
- Why use `npm ci` instead of `npm install` in CI? (Deterministic).
- How do you handle secrets (API Keys) in CI? (GitHub Secrets).

# 🤖 AI Tutor Prompts

"Generate a Jenkinsfile pipeline for Playwright API tests."

# 💡 Lightbulb Reflection

API tests are fast. You can run them on every commit (Pre-Merge), whereas full UI suites might run nightly or only on Merge.

# 🎯 Interview Prep

"How do you view test results if the CI job fails?"

# 🔗 Official References

- https://playwright.dev/docs/ci
- https://playwright.dev/docs/test-reporters
