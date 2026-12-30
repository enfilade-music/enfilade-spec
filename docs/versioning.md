# API Versioning Policy

- Base path: `/api/v1`.
- Major versions change **only** on breaking contract changes.
- Additive changes (new endpoints, optional fields, new enum values with documented fallback) are permitted within `v1`.
- Deprecated endpoints emit `Deprecation` and `Sunset` HTTP headers before removal.
- Specification releases follow Semantic Versioning (`vMAJOR.MINOR.PATCH`).
