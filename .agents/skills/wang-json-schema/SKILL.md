---
name: wang-json-schema
description: "Validate the documented JSON Schema subset and structured error paths."
---

<!-- wang-library-agent-skill:v1 -->
# wang-json-schema

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-json-schema`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `5b7951581601e67c23e9557498a6fb22aa5601cb` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: wjson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `json_schema = { git = "https://github.com/neko233-com/wang-json-schema", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import json_schema;`. Do not silently update an existing lock.

## Choose the API

`ResolvePointer`, `Validate`

- Use explicit required/type/property/item constraints; inspect result paths and carefully escape JSON Pointer tokens.

## Boundaries

- Subset only; no full spec dialect, remote refs or replacement for application authorization.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/JsonSchema.test.wang`.
- Example from repo root: `wang test tests/JsonSchema.test.wang --strict -j 1` and `wang test tests/JsonSchema.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
