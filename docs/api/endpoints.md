---
title: Endpoints
description: List all AneePay API endpoints for payments, reports, links, x402, gasless checkout, and documentation, relative to the public base URL.
---

# Endpoints

All paths below are relative to the base URL `https://api.aneepay.com`
([overview](overview.md)). Full request/response schemas live in
[ReDoc](openapi-and-redoc.md).

## Payment API

| Method | Path | Required scope | Purpose | Details |
| --- | --- | --- | --- | --- |
| POST | `/payments/` | `payments:write` | Create a payment, get a hosted `checkout_url` | [Create a payment](../payments/create-payment.md) |
| POST | `/payments/split/` | `payments:write` | Prepare an unsigned split payment (1-100 recipients, shares in bps) | [Split and batch payments](../payments/split-payments.md) |
| POST | `/payments/batch/` | `payments:write` | Prepare an unsigned batch payment (1-100 explicit recipients) | [Split and batch payments](../payments/split-payments.md) |
| GET | `/payments/{payment_id}` | Public | Read one payment by UUID | [Status and polling](../payments/status-and-polling.md) |
| GET | `/accounts/{account_id}/payments` | `payments:read` | Paginated list of an account's payments with filters | [Reconciliation](../payments/reconciliation.md) |

Standard creation returns `200` with `{id, operation_id, status, checkout_url}`.
Split and batch preparation returns `200` with `{id, operation_id, status:
"prepared", transaction, preview, link_slug}`; the API never signs or
broadcasts the transaction.
`GET /payments/{payment_id}` is public by design: the payment UUID is the
capability. Listing an account's payments requires a key with `payments:read`,
and the key's account must equal the `account_id` in the path — otherwise the
request fails with `403 account_id_mismatch`
([Authentication](authentication.md)).

!!! note "Trailing slashes matter"

    The collection endpoints end with a slash: `POST /payments/`,
    `POST /payments/split/`, and `POST /payments/batch/`. Calling `POST
    /payments` without it redirects (`307`) to the canonical path, so keep the
    slash and avoid depending on the redirect. Hidden aliases without the
    trailing slash exist for split and batch preparation, but use the canonical
    paths. `GET /payments/` answers `405`.

## Reports API

CSV exports for reconciliation, scoped to one account. Both endpoints require
the `reports:read` scope, and the key's account must equal `account_id` in the
path — otherwise the request fails with `403 account_id_mismatch`.

| Method | Path | Required scope | Purpose | Details |
| --- | --- | --- | --- | --- |
| GET | `/accounts/{account_id}/reports/payments.csv` | `reports:read` | Export account payments as CSV with date, token, and status filters | [Reconciliation](../payments/reconciliation.md#csv-reports-in-the-api) |
| GET | `/accounts/{account_id}/reports/ledger.csv` | `reports:read` | Export account ledger entries as CSV with date, token, and status filters | [Reconciliation](../payments/reconciliation.md#csv-reports-in-the-api) |

Both endpoints return `text/csv; charset=utf-8` with a UTF-8 BOM as an
attachment named `payments_YYYY-MM-DD.csv` or `ledger_YYYY-MM-DD.csv`. There
is no pagination or row cap; narrow the filters when the account has many
payments. Invalid dates, token values, or `account_id` fail with `422
validation_error`.

## Payment Links API

| Method | Path | Required scope | Purpose | Details |
| --- | --- | --- | --- | --- |
| POST | `/links` | `payments:write` | Create an immutable payment link (OpenAPI summary: **Create a Payment Link**) | [Payment links](../payments/payment-links.md#api-endpoints) |
| GET | `/links` | `payments:read` | List payment links with pagination and optional `status` filter | [Payment links](../payments/payment-links.md#api-endpoints) |
| POST | `/links/{slug}/close` | `payments:write` | Close a link idempotently; unknown or unowned link returns `404 link_not_found` | [Payment links](../payments/payment-links.md#api-endpoints) |
| GET | `/links/{slug}` | Public capability | Resolve link parameters and preview without creating a payment | [Payment links](../payments/payment-links.md#api-endpoints) |
| POST | `/links/{slug}/prepare` | Public capability | Create or reuse a prepared payment and return its unsigned transaction | [Payment links](../payments/payment-links.md#api-endpoints) |

Link creation accepts `kind` (`standard`, `split`, `batch`), `token`,
`network`, `deadline` (future, at most 30 days ahead), optional `description`,
`cardinality` (`one`, `several`, `unlimited`), `max_payments` when `several`,
and kind-specific `amount`, `shares`, or `recipients`. The public resolver and
prepare endpoints are rate-limited to 120 requests per minute per IP; they
return `404 link_not_found`, `410 link_expired`, `410 link_closed`, or
`429 rate_limited`. The main-site proxy for prepare has a 30 requests per
minute limit and returns `503 link_prepare_unavailable` when the API is
unavailable.

## x402 facilitator API

| Method | Path | Required scope | Purpose | Details |
| --- | --- | --- | --- | --- |
| GET | `/x402/supported` | Public | Supported schemes, networks, and signers | [Facilitator API](../x402/facilitator-api.md) |
| GET | `/x402/merchant` | `payments:read` | Your `pay_to` clone address per network | [Facilitator API](../x402/facilitator-api.md) |
| POST | `/x402/verify` | Public | Verify a signed payment authorization (x402 v2 section 7.1) | [Facilitator API](../x402/facilitator-api.md) |
| POST | `/x402/settle` | `payments:write` | Settle an authorization (x402 v2 section 7.2) | [Facilitator API](../x402/facilitator-api.md) |

Protocol-level failures from `verify`/`settle` are `200` responses with
`isValid: false` or `success: false` and a spec-level error code — they are not
HTTP errors. Transport errors still use the shared problem+json envelope.

## Gasless checkout API

These endpoints serve the hosted checkout for a standard USDC payment on Polygon
mainnet. The browser reaches them through same-origin proxies on `aneepay.com`;
a merchant backend does not call them. The customer's wallet signs an EIP-3009
authorization, and AneePay broadcasts it and pays the gas.

| Method | Path | Required scope | Purpose | Details |
| --- | --- | --- | --- | --- |
| GET | `/gasless/config?payment_id=<uuid>` | Public | Signing offer for an existing payment | [Gasless payments](../payments/gasless-payments.md) |
| POST | `/gasless/settle` | Public | Broadcast the signed authorization | [Gasless payments](../payments/gasless-payments.md) |

Only standard payments (`payment_type: A`) in USDC on Polygon mainnet are
eligible; sandbox, split and batch payments, USDT, and DAI answer
`409 gasless_not_available`.
Errors use `code` values such as `authorization_expired` and
`insufficient_funds` — see [Gasless payments](../payments/gasless-payments.md).

## Documentation endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/` | Redirects to `/redoc`. |
| GET | `/redoc` | Human-readable API documentation. |
| GET | `/openapi.json` | OpenAPI 3.1 document (machine-readable contract). |

## Related endpoints on the main site

These are served by the main `aneepay.com` application, not the API host, and
are documented in their own sections:

| Endpoint | Purpose |
| --- | --- |
| `GET /payments/{payment_id}/status/` | Small public status JSON for integrations; rate-limited to 120 requests per minute per IP. |
| `GET /accounts/{account_id}/metrics/` | Prometheus text metrics for one account — treat the URL as secret ([Metrics](../dashboard/metrics.md)). |
| `GET /dashboard/payments/export/` | CSV export from the dashboard ([Payments and export](../dashboard/payments-and-export.md)). |
| `GET /dashboard/ledger/export/` | Ledger CSV export from the dashboard ([Payments and export](../dashboard/payments-and-export.md#ledger-csv-export)). |
| `GET /p/<slug>` | Public payment link page; redirects active links to `/pay/?link=<slug>` ([Payment links](../payments/payment-links.md)). |
| `POST /links/{slug}/prepare/` | Same-origin prepare proxy used by the dApp, rate-limited to 30 requests per minute per IP. |

## Related sections

- [Authentication](authentication.md) — which endpoints need an API key and which scope.
- [Errors](errors.md) — shared error contract for every endpoint.
- [OpenAPI and ReDoc](openapi-and-redoc.md) — schemas and client generation.
- [Reconciliation](../payments/reconciliation.md) — payment listing and CSV reports.
- [Payment links](../payments/payment-links.md) — link creation, resolution, and preparation.
- [Webhooks](../webhooks/overview.md) — outbound status events.
