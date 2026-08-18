---
name: code-review
description: Perform a focused read-only code review of a pull request, commit, branch diff, or selected files. Find correctness bugs, regressions, security issues, performance risks, maintainability hazards, and missing tests with precise file and line references. Use when asked to review code or give review comments.
---

# Code Review

Review the actual change in repository context. Findings must be actionable and supported by evidence.

## Workflow

1. Read local review guidance and determine the comparison base and review scope.
2. Inspect the full diff plus relevant surrounding code, callers, configuration, migrations, and tests. Do not rely on the commit message alone.
3. Trace changed inputs and outputs. Check error handling, authorization, validation, concurrency, resource cleanup, compatibility, performance, and user-visible behavior.
4. Check whether tests prove the changed behavior, including failure and boundary paths. Run focused checks when the environment permits.
5. Record only defects or material risks. Rank findings `P0` to `P3`; cite the narrowest file and line location, explain the failure scenario, and propose a concrete remediation.
6. Re-check each finding against the current code so that comments are not stale, speculative, or duplicates.

## Safety Rules

- Keep the review read-only unless the user explicitly requests fixes.
- Do not report formatting preferences, hypothetical issues without an execution path, or findings contradicted by repository conventions.
- Do not expose secrets or sensitive data while inspecting logs, fixtures, or configuration.
- Record commands that were not run and why; never imply that unrun checks passed.

## Output

Return findings first, ordered by severity, followed by open questions, checks run, residual risk, and a concise review summary. If there are no findings, say so and list test gaps or residual risk.
