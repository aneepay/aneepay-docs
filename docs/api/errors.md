---
title: Errors
description: Understand RFC 7807 errors from the AneePay API, common HTTP status codes, and recommended client rules for retries and logging.
---

# Errors

Every error from the public API uses **RFC 7807** with
`Content-Type: application/problem+json`.

## Error format

```json title="401 response"
{
  "type": "about:blank",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Invalid or missing API key",
  "instance": "/payments/",
  "code": "invalid_api_key",
  "request_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479"
}
```

| Field | Meaning |
| --- | --- |
| `code` | Machine-readable code — **branch on this, not on `detail`**. |
| `request_id` | Correlation id for support; taken from your `X-Request-ID` header if you send one, otherwise generated. |
| `instance` | Request path that produced the error. |
| `type` | Always `about:blank` — there is no per-error URL catalog. |

On `422 validation_error` the envelope additionally carries `errors[]` with
`loc`, `msg`, and `type` per field. Authentication failures are not `422`: a
missing or invalid API key is always `401 invalid_api_key`.

The complete field reference, examples, and the full code tables by status are
in the [Errors section](../errors/index.md) — one page, shared by the API, the
dashboard, and x402.

## Status codes at a glance

| Status | Codes |
| --- | --- |
| `400` | `invalid_x402_version`, `invalid_payload` — malformed x402 wire payloads (x402 endpoints only). |
| `401` | `invalid_api_key` — the key is missing, malformed, unknown, or revoked. |
| `403` | `ip_not_allowed`, `scope_denied`, `account_not_safe`, `domain_mismatch`, `account_id_mismatch`, `account_error` |
| `404` | `payment_not_found`, `link_not_found`, `http_error` (unknown path) |
| `410` | `link_expired`, `link_closed` |
| `413` | `payload_too_large` — request body above 1 MiB, on any method. |
| `422` | `validation_error`, `invalid_amount_precision`, `invalid_amount`, `unsupported_token`, `link_kind_mismatch`, `split_sandbox_unsupported`, `batch_sandbox_unsupported` |
| `429` | `rate_limited` — per-IP limit hit; honour `Retry-After`. |
| `500` | `payment_creation_failed`, `payment_error`, `split_payment_error`, `batch_payment_error`, `link_error`, `database_error`, `domain_error`, `internal_error` |
| `503` | `split_payment_unavailable`, `batch_payment_unavailable`, `link_prepare_unavailable`, `service_busy` |

!!! note "No `400` from the payment endpoints"

    Payment and account endpoints never answer `400` (body/schema problems are
    `422`). They do answer `429 rate_limited` and `413 payload_too_large`
    themselves — rate limits are in-app and per IP, not only at the edge (see
    [Errors](../errors/index.md#429-rate-limited)). The x402 endpoints
    additionally return `400` for malformed wire payloads and
    `503 service_busy` when too many `verify`/`settle` calls run at once.

## Client rules

1. Branch on `code`, not on `detail` text.
2. Treat `5xx` and network failures as retryable, with backoff and
   [idempotency precautions](../payments/idempotency-and-retries.md).
3. Treat `401`, `403`, and `422` as non-retryable. Fix the credential, the
   request, or the account configuration; for a web account,
   `account_not_safe` requires domain remediation, not a code change.
4. Log `request_id` for every failed request; it is what support needs.

The rules, with a decision table, are spelled out in
[Errors](../errors/index.md#client-error-handling-rules).

## Related sections

- [Authentication](authentication.md) — what produces `401 invalid_api_key` and the `403` auth codes.
- [Errors section](../errors/index.md) — full code reference.
- [Troubleshooting](../troubleshooting.md) — symptom -> cause -> fix.
- [x402 troubleshooting](../x402/troubleshooting.md) — x402-specific failures.
