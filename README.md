# Engineering Agent Skills

Reusable engineering workflows for coding agents. The collection covers test generation, code review, API documentation, contract compatibility, security, end-to-end QA, release preparation, and merge gates.

## Install

Install all skills into Codex:

```bash
npx skills add fusuzhenxin/engineering-agent-skills --skill "*" -a codex -y
```

Install one skill:

```bash
npx skills add fusuzhenxin/engineering-agent-skills --skill unit-test-gen -a codex -y
```

Install globally with `-g` when the skills should be available across projects. List installed skills with:

```bash
npx skills list -a codex
```

## Skills

| Skill | Purpose |
| --- | --- |
| `unit-test-gen` | Generate focused, deterministic unit and regression tests. |
| `code-review` | Review a diff and report actionable defects with file and line references. |
| `api-docs` | Generate or update API reference documentation from code and schemas. |
| `api-contract` | Detect API breaking changes and define compatibility or migration actions. |
| `security-audit` | Audit code, dependencies, secrets, and configuration for security risks. |
| `e2e-qa` | Verify critical user workflows through the approved test or browser tooling. |
| `release-manager` | Prepare versions, release notes, artifact checks, rollout, and rollback plans. |
| `pr-gate` | Combine correctness, tests, compatibility, security, and operational checks before merge. |

## Use

Invoke a skill explicitly in a Codex task with `$skill-name`:

```text
$unit-test-gen
为 src/services/user.ts 补充单元测试，遵循当前项目的测试框架和 fixture 风格，覆盖正常、异常和边界情况，并运行相关测试。
```

```text
$code-review
审查当前分支相对 main 的全部变更，只报告真实、可复现的问题，并附文件路径、行号、严重级别和修复建议。
```

```text
$api-docs
根据当前 API 实现、OpenAPI 定义和测试，更新 docs/api.md。不要猜测未验证的字段或错误码，并运行文档校验。
```

Other useful entry points are `$security-audit`, `$e2e-qa`, `$api-contract`, `$release-manager`, and `$pr-gate`.

Skills can also be triggered by natural-language requests when the task matches their descriptions. Explicit invocation is recommended when several workflows could apply.

## Repository Layout

```text
skills/
  api-contract/
  api-docs/
  code-review/
  e2e-qa/
  pr-gate/
  release-manager/
  security-audit/
  unit-test-gen/
```

Each skill contains a required `SKILL.md` and optional agent UI metadata in `agents/openai.yaml`. The package follows the directory and frontmatter conventions discovered by `npx skills add`.

## Development

Run the local discovery check before publishing changes:

```bash
npx skills@latest add . --list
```

Every `SKILL.md` must contain YAML frontmatter with only the required `name` and `description` fields. Keep workflows concise, prefer repository-native commands, report skipped checks, and never claim a command passed unless it was run.

## Scope and Safety

These skills provide reusable instructions; they do not grant access to external systems by themselves. GitHub, CI, issue trackers, browsers, monitoring systems, and deployment targets still require the relevant local tools, MCP connections, credentials, and user authorization.
