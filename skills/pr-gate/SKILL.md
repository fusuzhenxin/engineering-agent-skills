---
name: pr-gate
description: Review a pull request, branch diff, or local change set for correctness, regressions, testing gaps, API and database compatibility, security-sensitive changes, and release risk. Use before opening or approving a PR, before merging, or when asked for a change-risk report.
---

# PR Gate

Produce an evidence-backed merge-readiness report. Treat the repository's local instructions, CI configuration, and review conventions as authoritative.

## Workflow

1. Establish scope. Read repository guidance (`AGENTS.md`, `CONTRIBUTING`, review templates), inspect the current branch and base branch, and identify generated or vendored files.
2. Inspect the complete diff and the surrounding code. Trace changed behavior to callers, persistence, API boundaries, background jobs, and user-visible flows.
3. Check correctness first: null and error paths, concurrency, retries, transactions, authorization, input validation, compatibility, and unintended behavior changes.
4. Check tests. Run the narrowest relevant tests first, then required lint, typecheck, build, or integration checks. Add or recommend tests for changed behavior when coverage is insufficient.
5. Check operational impact: migrations, configuration, feature flags, observability, performance, rollout, and rollback.
6. Report only actionable findings. Label each finding `P0` to `P3`, cite file and line, explain impact, and give a concrete fix. Do not report style preferences as defects.

## Safety Rules

- Never approve based only on a summary or passing unit tests; inspect the diff.
- Do not modify code unless the user explicitly requests fixes. A review is read-only by default.
- Do not claim a check passed unless it was actually run and record the exact command and result.
- Treat missing credentials, unavailable services, and skipped tests as explicit residual risk.

## Output

Return sections in this order:

1. `Findings`, ordered by severity, with file/line references.
2. `Open questions and assumptions`.
3. `Checks run`, including skipped checks and reasons.
4. `Merge recommendation`: `approve`, `approve with follow-up`, or `changes requested`.
