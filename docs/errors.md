# Error Contract (RFC 9457)

All non-2xx JSON responses use `Content-Type: application/problem+json` and include:

- `type`: Stable URI identifying the error class.
- `title`: Short human-readable summary.
- `status`: HTTP status code.
- `detail`: Optional contextual message (never includes secrets, tokens, or filesystem stack traces).
- `code`: Machine-readable enum string (e.g., `NOT_FOUND`, `STORAGE_UNAVAILABLE`).
- `request_id`: Correlation ID matching the `X-Request-Id` response header.
- `retryable`: Boolean indicating whether a client retry may succeed.
