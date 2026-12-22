---
title: Errors
description: Read RFC 7807 API error responses, look up status codes and error codes, inspect validation error details, and apply client error-handling rules.
---

# Errors

All API errors follow **RFC 7807** with `Content-Type: application/problem+json`.
Every error response carries a machine-readable
`code` you can switch on, plus a `request_id` for support requests.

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

| Field       | Meaning                                                                     |
| ----------- | --------------------------------------------------------------------------- |
| `type`      | Always `about:blank` for now — no per-error catalog URLs.                   |
| `title`     | Short human-readable problem summary.                                       |
| `status`    | HTTP status, duplicated for convenience.                                    |
| `detail`    | Stable human-readable description.                                          |
| `instance`  | Request path that produced the error.                                       |
| `code`      | **Machine-readable code — branch on this, not on `detail`.**               |
| `request_id`| Correlation id for support; falls back to `-` if absent.                    |
| `errors[]`  | Present only on `validation_error`: per-field `loc` / `msg` / `type`.       |

!!! tip "Log `request_id`"

    When you contact support about a failed request, include `request_id` —
    it links the answer to the server-side logs.

## Status and code reference

### 401 — authentication

| `code`             | When                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------- |
| `invalid_api_key`  | The `Authorization` header is absent, is not `Bearer ak_<prefix>_<secret>`, or the key is unknown, malformed, or revoked. All four cases return the same response, so it does not reveal whether a prefix exists. |

### 403 — authorization / account policy

| `code`             | When                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------- |
| `ip_not_allowed`   | The client IP is outside the allowlist configured on the API key. |
| `scope_denied`     | The key does not carry the scope the endpoint requires, for example `payments:write` on `POST /payments/` or `payments:read` on `GET /accounts/{account_id}/payments`. |
| `account_not_safe` | Web account flagged `is_safe: false` (domain reputation review). Sandbox bypasses this check. |
| `domain_mismatch`  | `Origin` header host does not match the web account's registered `domain` (secondary check). |
| `account_id_mismatch` | `GET /accounts/{account_id}/payments` used a key that belongs to a different account. |
| `account_error`    | Fallback when the key is valid but the account lookup itself fails. |

### 404 — not found

| `code`            | When                                     |
| ----------------- | ---------------------------------------- |
| `payment_not_found` | Payment UUID does not exist (public endpoint — see [Security](../payments/security-and-privacy.md)). |
| `link_not_found` | Unknown payment link slug, or a link not owned by the authenticated account. |

### 410 — payment link gone

| `code` | When |
| --- | --- |
| `link_expired` | The payment link deadline has passed. |
| `link_closed` | The link was closed by the merchant or reached its payment limit. |

### 422 — request validation

| `code`                     | When                                                                     |
| -------------------------- | ------------------------------------------------------------------------ |
| `validation_error`         | Body/query failed schema validation. `errors[]` lists `loc`/`msg`/`type` per field. |
| `invalid_amount_precision` | Amount has more decimal places than the token supports; the API rejects it without rounding. |
| `invalid_amount`           | Payment amount or a computed split recipient share is not positive. |
| `unsupported_token`        | Token is not supported for the selected network. |
| `link_kind_mismatch`       | `link_slug` on a typed split or batch endpoint belongs to a different link kind. |
| `split_owner_not_recipient`| Legacy error code for splits whose account wallet is missing from recipients. |
| `split_sandbox_unsupported`| Sandbox split payments are not available on this deployment: the Amoy Batch contract is not configured. |
| `batch_sandbox_unsupported`| Sandbox batch payments are not available on this deployment: the Amoy Batch contract is not configured. |

### 413 — payload too large

| `code`                  | When                                                                 |
| ----------------------- | -------------------------------------------------------------------- |
| `payload_too_large`     | The request body exceeds 1 MiB. Enforced for **every** method, including `GET`, before routing — a large body on a read endpoint is rejected the same way. |

### 429 — rate limited

| `code`           | When                                                                       |
| ---------------- | -------------------------------------------------------------------------- |
| `rate_limited`   | The per-IP fixed-window limit for the endpoint was exceeded. The response carries a `Retry-After` header with the number of seconds to wait. |

| Endpoint | Limit |
| --- | --- |
| `GET /payments/{payment_id}` | 600 requests per minute per IP |
| `POST /x402/verify` | 120 requests per minute per IP |
| `GET /links/{slug}` and `POST /links/{slug}/prepare` | 120 requests per minute per IP |
| `POST /links/{slug}/prepare/` (main site proxy) | 30 requests per minute per IP |
| `GET /payments/{payment_id}/status/` (main site) | 120 requests per minute per IP |
| `GET /dashboard/payments/export/` (main site, session) | 60 requests per minute per IP |

Limits are counted in memory per application process. Retrying immediately does
not help — honour `Retry-After`, then back off. `POST /payments/`,
`POST /payments/split/`, `GET /accounts/{account_id}/payments`, and the whole
x402 settle path have no in-app per-minute limit.

### 503 — temporarily unavailable

| `code`           | When                                                                       |
| ---------------- | -------------------------------------------------------------------------- |
| `service_busy`   | Too many concurrent `POST /x402/verify` (20) or `POST /x402/settle` (5) requests are in flight. Returns `Retry-After: 1`; retry shortly. |
| `split_payment_unavailable` | Split payment contract is not configured on this deployment for that network. |
| `batch_payment_unavailable` | Batch payment contract is not configured on this deployment for that network. |
| `link_prepare_unavailable` | The main-site `/links/{slug}/prepare/` proxy could not reach the API service. |

### 5xx — server side

| `code`                    | HTTP | When                                                        |
| ------------------------- | ---- | ----------------------------------------------------------- |
| `payment_creation_failed` | 500  | The payment could not be created.                           |
| `payment_error`           | 500  | Generic payment-domain failure.                             |
| `split_payment_error`     | 500  | Unclassified split-payment failure.                         |
| `batch_payment_error`     | 500  | Unclassified batch-payment failure.                         |
| `link_error`              | 500  | Unclassified payment-link failure.                          |
| `database_error`          | 500  | Temporary storage failure.                                  |
| `domain_error`            | 500  | Unclassified domain failure.                                |
| `internal_error`          | 500  | Internal server error — details never leave the server.     |

### 405 and other framework-level errors

Unknown paths (`404`), wrong methods (`405`), and other framework-level errors use
`code: "http_error"` in the same problem+json envelope.

!!! note "Which statuses the application really emits"

    Payment and account endpoints do not emit `400` (body problems are `422`),
    but they do emit `413 payload_too_large` and `429 rate_limited` themselves —
    these are not reserved for an edge proxy. The x402 endpoints additionally
    return `400` for malformed wire payloads and `503 service_busy` when the
    verify/settle concurrency limit is hit. The dashboard CSV export endpoint
    (session-authenticated, not the public API) returns `429`/`413`/`400`
    responses — see [Reconciliation](../payments/reconciliation.md).

## Validation errors in detail

```json title="422 response"
{
  "type": "about:blank",
  "title": "Request Validation Failed",
  "status": 422,
  "detail": "Request validation failed",
  "instance": "/payments/",
  "code": "validation_error",
  "request_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "errors": [
    {
      "loc": ["body", "amount"],
      "msg": "Input should be greater than 0",
      "type": "greater_than"
    }
  ]
}
```

- `loc` starts with the request part (`body`, `query`) followed by the field path.
- `msg` is human-readable; `type` is the machine tag from the validator.
- `POST /payments/` rejects unknown fields — a typo like `"amt"` produces a
  422, not a silent default.

## Client error-handling rules

1. Branch on `code`, not on `detail` text.
2. Treat any 5xx and network errors as **retryable** (with backoff and
   [idempotency precautions](../payments/idempotency-and-retries.md)).
3. Treat `401`, `403`, and `422` as **your bug**: fix the credential, the
   source IP, the scopes, or the request. Do not blind-retry.
4. On `payment_not_found` during reconciliation, verify the id came from
   `POST /payments/` or the payments list — never from user input.

## Next

- [Sandbox](../sandbox.md) — test without real funds.
- [Troubleshooting](../troubleshooting.md) — symptom → cause → fix.
