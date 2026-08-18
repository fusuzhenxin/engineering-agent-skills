---
name: api-contract
description: Analyze or evolve an OpenAPI, GraphQL, gRPC, or JSON API contract; detect breaking changes, generate compatibility tests and mocks, and update API documentation or SDKs. Use when changing endpoints, schemas, request or response fields, error formats, authentication, or versioning.
---

# API Contract

Preserve the repository's source of truth. Do not edit generated artifacts until the contract source and generation command are identified.

## Workflow

1. Locate the contract source, generation configuration, consumers, examples, fixtures, and compatibility policy. Identify the comparison base (usually the merge base or last released version).
2. Normalize and inspect the proposed contract. Track endpoints, methods, parameters, required fields, enum values, status codes, error shapes, auth scopes, pagination, idempotency, and defaults.
3. Classify changes:
   - Breaking: removed or renamed operations/fields, stricter validation, changed types, newly required inputs, incompatible auth, or changed semantics.
   - Potentially breaking: enum expansion for strict clients, ordering changes, limits, timing, or undocumented behavior changes.
   - Compatible: additive optional fields, new endpoints, or explicitly versioned behavior.
4. Run contract linting, diff, schema validation, generated-code checks, and focused consumer or provider tests. Prefer repository scripts over ad hoc commands.
5. For breaking changes, propose a migration path: deprecation window, dual-read/write, versioning, feature flag, fallback, or coordinated rollout.
6. Update only requested artifacts. Keep generated output reproducible and record the exact generation command.

## Safety Rules

- Never label a change compatible without checking real consumers or documented compatibility rules.
- Preserve unknown fields and forward compatibility where the protocol allows it.
- Do not send test traffic to production unless explicitly authorized.
- Do not claim SDKs or docs are synchronized unless generation and diff checks passed.

## Output

Return:

1. Contract source and comparison base.
2. A change table with operation/schema, classification, affected consumers, and evidence.
3. Checks run and generated artifacts changed.
4. Required migration, rollout, and documentation actions.
