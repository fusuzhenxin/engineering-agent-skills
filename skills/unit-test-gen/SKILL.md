---
name: unit-test-gen
description: Generate focused unit tests for new or existing code by following the repository's test framework, fixtures, mocks, naming, and coverage conventions. Use when asked to add unit tests, increase coverage, test a function or module, or create regression tests for a bug.
---

# Unit Test Generator

Add tests that express observable behavior and fit the existing test suite. Preserve production behavior unless the user explicitly asks for a fix.

## Workflow

1. Read repository instructions and identify the test runner, test scripts, coverage configuration, fixture factories, mocking rules, and nearby examples.
2. Inspect the target implementation and its callers. List normal behavior, boundary values, invalid input, error paths, state transitions, retries, and important side effects.
3. Choose the narrowest test level that proves the behavior. Prefer real pure functions and existing fakes; mock only external boundaries such as time, network, filesystem, queues, or randomness.
4. Write deterministic tests with one clear behavior per test. Match local naming and assertion style. Avoid testing private implementation details or duplicating framework behavior.
5. Run the focused test file, then relevant package tests and coverage when practical. Fix test setup or assertions rather than weakening the behavior under test.
6. For a bug, add a regression test that fails before the fix when possible, then verify it passes after the fix.

## Safety Rules

- Do not claim coverage improved without running the configured coverage command.
- Do not introduce sleeps, order dependence, global mutable state, real credentials, or production calls.
- Keep fixtures minimal and do not rewrite unrelated tests for style.
- Report untestable behavior and missing seams as design observations instead of fabricating coverage.

## Output

Return changed test files, behaviors covered, commands and results, coverage delta when measured, and any remaining gaps.
