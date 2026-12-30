# enfilade-spec

Canonical API specifications, schemas, and protocol documentation for the **enfilade** music streaming ecosystem.

## License

Apache-2.0 — see [LICENSE](LICENSE).

## Contents

- `openapi/enfilade-v1.yaml` — OpenAPI 3.1 specification for the native `/api/v1` API.
- `docs/versioning.md` — Semantic versioning and backward-compatibility rules.
- `docs/errors.md` — RFC 9457 Problem Details error contract and standard codes.

## Consuming This Specification

Consumers (`enfilade-server`, `enfilade-web`, `enfilade-desktop`, `enfilade-mobile`) pin a released SemVer tag of `enfilade-spec` and must never depend on it through implicit relative filesystem paths.

## Current Version

`v0.1.0-draft` (Milestone 1 server foundation endpoints).
