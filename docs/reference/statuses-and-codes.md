---
title: Statuses and error codes
description: Find every public AneePay payment status, API error code, x402 error code, partner status, and network availability reference in one place.
---

# Statuses and error codes

One place for every public status value and error code family. Trigger
conditions, payloads, and handling rules live in the linked pages — this page
is the index you scan first.

## Payment statuses

| Status | Meaning | First seen in |
| --- | --- | --- |
| `prepared` | Split, batch, or linked payment returned as an unsigned transaction; the customer has not submitted it yet | `POST /payments/split/`, `/payments/batch/`, `/links/{slug}/prepare` |
| `pending` | Payment created; waiting for on-chain confirmation | `POST /payments/` response, status polling |
| `success` | Settlement confirmed on-chain; final | Webhook, `GET /payments/{id}` |
| `failed` | Settlement did not complete; final | Webhook, `GET /payments/{id}` |
| `cancelled` | Administrative/manual marker; final. Never produced by the payment flow | `GET /payments/{id}` |

There is no customer cancellation and no refund: a pending payment moves to
`success` or `failed` — see
[Payment lifecycle](../getting-started/payment-lifecycle.md). `cancelled` exists
only for support interventions and is never emitted by the API or the listener.
Webhooks fire only for `success`.

## API error codes

All API errors use RFC 7807 `application/problem+json` with a machine-readable
`code` and a `request_id`. Full semantics and client rules:
[Errors](../errors/index.md).

| HTTP status | Codes |
| --- | --- |
| 400 | `invalid_x402_version`, `invalid_payload` (x402 transport only) |
| 401 | `invalid_api_key` (header missing, malformed, unknown, or revoked key) |
| 403 | `ip_not_allowed`, `scope_denied`, `account_not_safe`, `domain_mismatch`, `account_id_mismatch`, `account_error` |
| 404 | `payment_not_found`, `link_not_found` |
| 410 | `link_expired`, `link_closed` |
| 413 | `payload_too_large` (body over 1 MiB, on any method) |
| 422 | `validation_error`, `invalid_amount_precision`, `invalid_amount`, `unsupported_token`, `link_kind_mismatch`, `split_sandbox_unsupported`, `batch_sandbox_unsupported` |
| 429 | `rate_limited` (per-IP limit, carries `Retry-After`) |
| 500 | `payment_creation_failed`, `split_payment_error`, `batch_payment_error`, `link_error`, `database_error`, `payment_error`, `domain_error`, `internal_error` |
| 503 | `split_payment_unavailable`, `batch_payment_unavailable`, `link_prepare_unavailable`, `service_busy` (x402 verify/settle concurrency) |
| other | `http_error` (framework-level 404, 405, …) |

Validation failures add an `errors[]` array with `loc`, `msg`, and `type` per
field. A bare HTTP 400 never comes from the payment endpoints. Authentication
failures are never `422`: a missing, malformed, unknown, or revoked API key is
always `401 invalid_api_key`.

## x402 error codes

x402 responses travel on the wire as 402 offers or as problem+json bodies:

| HTTP status | Codes |
| --- | --- |
| 400 | `invalid_x402_version`, `invalid_payload` |
| 402 | `insufficient_funds`, `invalid_network`, `invalid_scheme`, `invalid_payment_requirements`, `invalid_transaction_state`, `settlement_pending`, `unexpected_verify_error`, `unexpected_settle_error`, and other verify/settle rejections |

The complete list with meanings lives in the
[Facilitator API](../x402/facilitator-api.md#protocol-error-codes); recovery
steps are in [x402 troubleshooting](../x402/troubleshooting.md).

## Partner statuses

| Surface | Values | Where |
| --- | --- | --- |
| Partner profile | `active` — accrual and withdrawals run; anything else does not accrue | [Partner overview](../partner/index.md) |
| Payout | `Pending`, `Processing`, `Paid`, `Failed` | [Commissions and payouts](../partner/commissions-and-payouts.md#payout-history) |
| Commission | Accrued (available + paid out), then marked paid with its payout | [Commissions and payouts](../partner/commissions-and-payouts.md) |

## Network availability

| Network | Chain ID | Role |
| --- | --- | --- |
| Polygon mainnet | 137 | Payment acceptance, x402 settlement, partner payouts |
| Amoy testnet | 80002 | Sandbox only (`?sandbox=yes` or link `network: amoy`), test USDC including split and batch payments; no x402 |

Full matrix with token addresses: the [Reference index](index.md) and
[Networks, tokens, and fees](../payments/networks-tokens-fees.md).

## Related sections

- [Errors](../errors/index.md) · [Troubleshooting](../troubleshooting.md)
- [Sandbox](../sandbox.md) · [API errors](../api/errors.md)
- [Status and polling](../payments/status-and-polling.md)
