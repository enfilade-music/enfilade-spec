# AGENTS.md — enfilade-spec

Canonical OpenAPI 3.1 specification and protocol contracts for the `enfilade` ecosystem.

## Scope & Rules
- `openapi/enfilade-v1.yaml` is the single source of truth for `/api/v1`.
- Changes inside `v1` must be **additive and backward compatible**. Breaking changes require a new major version (`v2`).
- All non-2xx JSON responses use RFC 9457 `application/problem+json` (`ProblemDetails`).
- Do not add speculative endpoints that have no agreed milestone or consumer.
- Keep `docs/versioning.md` and `docs/errors.md` aligned with the YAML contract.

## Validation
```bash
python3 -c "import yaml; yaml.safe_load(open('openapi/enfilade-v1.yaml'))"
```

## Commits
Use Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
