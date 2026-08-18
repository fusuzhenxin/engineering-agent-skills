---
name: api-docs
description: Generate or update API documentation from implementation, OpenAPI, GraphQL, gRPC, route definitions, schemas, examples, and tests. Use when asked to document an API, create reference pages, refresh endpoint docs, produce examples, or keep API docs synchronized with code.
---

# API Documentation

Make documentation traceable to the API source of truth and useful to an external consumer. Preserve the repository's format, navigation, and generated-file conventions.

## Workflow

1. Locate the API source: OpenAPI, GraphQL schema, protobuf, route declarations, validators, serializers, controller code, auth middleware, and contract tests. Identify generated files and the documentation build command.
2. Inventory each public operation: purpose, method and path, authentication, permissions, parameters, request body, validation, success responses, errors, pagination, idempotency, limits, rate behavior, and deprecation status.
3. Verify details against executable code and tests. Mark unknown behavior as unknown rather than inventing examples or status codes.
4. Produce or update reference pages with concise summaries, request/response examples, error cases, authentication guidance, and links between related operations. Keep examples valid and redact secrets.
5. Run schema validation, documentation generation, link checks, formatting, and relevant contract tests. Keep generated artifacts reproducible and record the command used.
6. Report undocumented endpoints, drift, ambiguous semantics, and breaking changes separately from completed documentation.

## Safety Rules

- Never document an endpoint as supported without verifying its route and behavior.
- Do not include real tokens, personal data, internal hostnames, or production identifiers in examples.
- Do not silently edit generated output when the source contract or generator is available.
- Do not claim synchronization until the documentation build or contract check passes.

## Output

Return updated documentation files, source evidence, generated artifacts, commands and results, unresolved gaps, and any compatibility or migration notes.
