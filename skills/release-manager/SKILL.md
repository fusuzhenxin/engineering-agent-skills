---
name: release-manager
description: Prepare a software release from repository history and current changes by determining version impact, generating release notes, checking migrations and dependencies, validating artifacts, and producing rollout and rollback instructions. Use before tagging, publishing, deploying, or announcing a release.
---

# Release Manager

Make release preparation reproducible and conservative. Follow the repository's versioning, changelog, CI, publishing, and deployment conventions.

## Workflow

1. Read release instructions, version files, changelog format, CI workflows, package manifests, migration tooling, and deployment configuration.
2. Establish the release range and target version. Derive the version from user-visible and compatibility-impacting changes, then record assumptions when automated semver is not possible.
3. Build a release inventory: features, fixes, breaking changes, security fixes, dependency changes, migrations, configuration changes, deprecations, and known limitations.
4. Run required quality gates: tests, lint, typecheck, build, packaging, contract checks, vulnerability checks, and smoke tests. Use the exact repository commands.
5. Validate artifacts: version consistency, reproducible generation, checksums, package contents, container metadata, migration ordering, and required provenance or SBOM files.
6. Draft release notes for users and operators. Include upgrade steps, migration timing, compatibility window, feature flags, monitoring signals, and rollback limits.
7. Do not tag, publish, deploy, or delete artifacts unless explicitly authorized. Stop before irreversible actions and present the final checklist.

## Safety Rules

- Never infer a successful deployment from a successful build.
- Treat irreversible database migrations and data changes as release blockers until rollback or recovery is documented.
- Do not include secrets, internal tokens, or unverified claims in release notes.
- Record skipped checks and external dependencies as residual risk.

## Output

Return:

1. Proposed version and rationale.
2. User-facing release notes.
3. Operator checklist with preflight, rollout, monitoring, and rollback steps.
4. Checks and artifact validation results.
5. Blockers, assumptions, and explicit approval points.
