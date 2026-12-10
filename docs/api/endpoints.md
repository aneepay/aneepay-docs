# Endpoints

All paths below are relative to the base URL `https://api.aneepay.com`
([overview](overview.md)). Full request/response schemas live in
[ReDoc](openapi-and-redoc.md).

## Payment API

| Method | Path | Required scope | Purpose | Details |
| --- | --- | --- | --- | --- |
| POST | `/payments/` | `payments:write` | Create a payment, get a hosted `checkout_url` | [Create a payment](../payments/create-payment.md) |
| POST | `/payments/split/` | `payments:write` | Create a split payment (1-100 recipients) | [Split payments](../payments/split-payments.md) |
| GET | `/payments/{payment_id}` | Public | Read one payment by UUID | [Status and polling](../payments/status-and-polling.md) |
| GET | `/accounts/{account_id}/payments` | `payments:read` | Paginated list of an account's payments with filters | [Reconciliation](../payments/reconciliation.md) |

Creation returns `200` with `{id, operation_id, status, checkout_url}`.
`GET /payments/{payment_id}` is public by design: the payment UUID is the
capability. Listing an account's payments requires a key with `payments:read`,
and the key's account must equal the `account_id` in the path — otherwise the
request fails with `403 account_id_mismatch`
([Authentication](authentication.md)).

!!! note "Trailing slashes matter"

    The collection endpoints end with a slash: `POST /payments/` and
    `POST /payments/split/`. Calling `POST /payments` without it redirects
    (`307`) to the canonical path, so keep the slash and avoid depending on the
    redirect. `GET /payments/` answers `405`, and `GET /payments/split` is read
    as a payment id, which fails with `422 validation_error`.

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
eligible; sandbox, splits, USDT, and DAI answer `409 gasless_not_available`.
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

## Related sections

- [Authentication](authentication.md) — which endpoints need an API key and which scope.
- [Errors](errors.md) — shared error contract for every endpoint.
- [OpenAPI and ReDoc](openapi-and-redoc.md) — schemas and client generation.
- [Webhooks](../webhooks/overview.md) — outbound status events.
