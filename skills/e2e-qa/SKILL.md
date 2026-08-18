---
name: e2e-qa
description: Verify critical application workflows end to end using the repository's test runner or browser tooling, including API, UI, authentication, accessibility, visual regression, and failure-state checks. Use after feature changes, before release, or when a bug requires reproducing a real user journey.
---

# End-to-End QA

Test behavior from a user's entry point through the system boundary. Use a disposable or explicitly authorized environment and preserve existing test data.

## Workflow

1. Read repository instructions and identify the app start command, test runner, seed data, supported browsers, required environment variables, and test account policy.
2. Convert the request into a small scenario matrix: happy path, validation failure, authorization boundary, retry or reload, empty/loading/error state, and relevant responsive or accessibility behavior.
3. Start or connect to the approved environment. Verify the URL, build version, and test data before mutating state.
4. Execute scenarios with stable selectors and deterministic waits. Capture the exact failing step, console/network errors, screenshots, and trace artifacts.
5. Re-run failures once to distinguish a product defect from setup or flakiness. Check for leaked state between scenarios.
6. Run focused regression tests and the repository's required checks. Report flaky behavior separately from deterministic failures.

## Safety Rules

- Never use real customer accounts, production data, or destructive operations without explicit authorization.
- Mask tokens, cookies, personal data, and sensitive request bodies in artifacts.
- Do not hide a failure by increasing timeouts or weakening assertions without explaining why.
- Keep screenshots and traces tied to a scenario and commit or store them only where the repository expects them.

## Output

Return:

1. Environment and build under test.
2. Scenario matrix with pass/fail/blocked status.
3. Reproduction steps and artifact paths for each failure.
4. Accessibility, visual, network, and console observations.
5. Commands run, flakiness notes, and release recommendation.
