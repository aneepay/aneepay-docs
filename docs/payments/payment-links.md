---
title: Payment links
description: Create reusable public payment links with fixed amounts, tokens, and descriptions, then track link payments through the API and webhooks.
---

# Payment links

A payment link is a reusable public URL (`/p/<slug>`) that carries fixed
payment parameters: kind, token, network, amount or recipient list, deadline,
description, and a payment limit. Share the link with customers; each payment
is prepared on the linked account when the customer opens the page and pays.

Payment links are separate from the hosted checkout returned by `POST /payments/`.
Creating a link does not create a payment. A payment is created only when the
customer starts the payment flow, and the resulting payment still uses the same
prepared transaction, confirmation, status, and webhook rules.

## Link kinds

| Kind | Parameters | Payment type created |
| --- | --- | --- |
| `standard` | `amount` | `D` (Batch Payment) prepared for one recipient — the account wallet |
| `split` | `amount` and `shares` (basis points, sum 10000) | `B` (Splits Payment) |
| `batch` | `recipients` with explicit gross amounts | `D` (Batch Payment) |

All three kinds prepare an unsigned transaction for
[`PolygonBatchPayment.pay`](../developers/contracts/batch-payment.md). Split
links calculate gross amounts from shares, while standard and batch links use
amounts directly. Every linked payment is paid by the customer's wallet, which
signs `approve` and `pay` and pays gas in POL — USDC included. Gasless checkout
does not apply to linked payments.

A `standard` link pays the account wallet directly; split and batch links pay
the recipient lists stored in the link. Include the account wallet among those
recipients when the merchant should receive part of the payment.

## Creating and managing links

You can create links in the dashboard under **Payment Links**
([dashboard guide](../dashboard/payment-links.md)) or through
`POST /links` with a `payments:write` API key. Link parameters are immutable
after creation; create a new link to change a price, recipient list, deadline,
or limit.

| Field | Rules |
| --- | --- |
| `kind` | `standard`, `split`, or `batch` |
| `token` | `usdt`, `usdc`, or `dai` (Amoy supports `usdc` only) |
| `network` | `polygon` or `amoy` |
| `deadline` | UTC timestamp in the future, at most 30 days ahead |
| `description` | At most 255 characters, default empty string |
| `cardinality` | `one` (default), `several`, or `unlimited` |
| `max_payments` | Required only when `cardinality` is `several`; 1..10000 |
| `amount` | Required for `standard` and `split`; positive decimal string within token decimals |
| `shares` | Required for `split`; 1..100 recipients, each `bps` greater than 0 and at most 10000, sum exactly 10000 |
| `recipients` | Required for `batch`; 1..100 recipients, each with a non-zero address and positive decimal `amount` |

The API applies the same address, amount, and kind-specific rules as
[split and batch payments](split-payments.md). Fields that do not belong to the
chosen kind are rejected.

The response is a link object:

```json title="link.json"
{
  "slug": "random-capability-token",
  "kind": "split",
  "status": "active",
  "token": "usdt",
  "network": "polygon",
  "description": "Order #123456",
  "deadline": "2026-12-31T12:00:00Z",
  "cardinality": "one",
  "max_payments": null,
  "amount": "19.50",
  "shares": [
    {"address": "0x1111111111111111111111111111111111111111", "bps": 7000},
    {"address": "0x2222222222222222222222222222222222222222", "bps": 3000}
  ],
  "recipients": [],
  "preview": {
    "total": "19.50",
    "fee": "0.0975",
    "net": "19.4025",
    "recipients": [
      {"address": "0x1111111111111111111111111111111111111111", "amount": "13.65", "net": "13.58175"},
      {"address": "0x2222222222222222222222222222222222222222", "amount": "5.85", "net": "5.82075"}
    ]
  },
  "url": "/p/random-capability-token",
  "created_at": "2026-12-19T10:00:00Z",
  "successful_payments": 0,
  "remaining_payments": 1
}
```

Use `POST /links/{slug}/close` or the dashboard **Close** button to stop a
link immediately. Closing is idempotent. The resolver and prepare endpoints
also update the stored status lazily when the deadline passes or a bounded
link reaches its payment limit.

## How a customer pays through a link

1. Open `/p/<slug>`. The main site checks the link and redirects to
   `/pay/?link=<slug>`, where the customer sees the immutable parameters, the
   fee and net preview, and, for split or batch links, the recipient breakdown.
2. The page requests `POST /links/{slug}/prepare`. The API locks the link row,
   checks the deadline, status, and remaining capacity, reuses the latest
   existing prepared payment for the link when there is one, or creates a new
   `PaymentInfo` row with status `prepared` and returns the unsigned
   transaction and preview.
3. The wallet approves the total and sends `pay`. The dApp verifies the
   `PaymentReceived` event and the matching `RecipientPaid` payouts in the
   receipt.
4. The page polls status until the AneePay listener observes the confirmation
   depth and marks the payment `success`. The account receives the same webhook
   as any other split or batch payment, with `event_id` equal to the payment
   UUID and a `payouts` array on split and batch results.

The browser reaches the prepare endpoint through the same-origin proxy
`POST /links/{slug}/prepare/` on `aneepay.com`; do not call the API host
directly from a payment page. `GET /links/{slug}` is a read-only resolver and
does not create a payment.

### Link status values

| Status | Meaning |
| --- | --- |
| `active` | Usable while the deadline has not passed and the payment limit is not exhausted |
| `expired` | The deadline has passed; resolving or preparing returns `410 link_expired` |
| `closed` | Closed by the merchant or exhausted its payment limit; resolving or preparing returns `410 link_closed` |

### Limits and concurrency

- `cardinality: one` allows one successful payment.
- `cardinality: several` allows up to `max_payments` successful payments.
- `cardinality: unlimited` has no successful-payment cap, but still expires at
  `deadline` and can be closed.
- Capacity counts both successful payments and occupied in-flight payments
  (`prepared` and `pending`), so concurrent prepares cannot overfill a bounded
  link. The prepare call locks the link row while validating and creating the
  payment.
- An expired or closed link returns `410 link_closed` from the public page and
  from prepare. An unknown slug returns `404`.

## API endpoints

| Method | Path | Scope | Purpose |
| --- | --- | --- | --- |
| `POST` | `/links` | `payments:write` | Create an immutable link (OpenAPI summary: **Create a Payment Link**) |
| `GET` | `/links` | `payments:read` | List links; supports `page`, `limit` (1..100, default 20), and `status` (`active`, `expired`, `closed`) |
| `POST` | `/links/{slug}/close` | `payments:write` | Close a link; idempotent; `404 link_not_found` when the account does not own it |
| `GET` | `/links/{slug}` | Public capability | Resolve link parameters and preview without creating a payment; rate-limited |
| `POST` | `/links/{slug}/prepare` | Public capability | Create or reuse a prepared payment and return its unsigned transaction; rate-limited |

`GET /links` returns `{items, total, page, limit, has_next}`. Resolver errors
are `404 link_not_found`, `410 link_expired`, `410 link_closed`, and
`429 rate_limited`. The public resolver and prepare endpoints share the
per-IP limit of 120 requests per minute; the main-site prepare proxy has its
own 30 requests per minute limit and returns `503 link_prepare_unavailable`
when the API cannot be reached.

## Webhook and status data

Linked payments carry `link_slug` in the prepared response and in
`payment_details`. After confirmation, `GET /payments/{id}` returns the normal
split or batch details (`recipients`, `fee`, `net_amount`, and `payouts`), and
the webhook includes `payouts` for split and batch payments. Use the payment's
`id`/`event_id` for fulfillment; never fulfill from the link page or the
customer's browser redirect.

## Errors

| Status | Code | When |
| --- | --- | --- |
| `401` | `invalid_api_key` | Missing, malformed, unknown, or revoked key on an account endpoint |
| `403` | `scope_denied` | The key lacks `payments:write` or `payments:read` |
| `403` | `account_not_safe` | Preparing a linked payment for a web account flagged `is_safe: false` |
| `404` | `link_not_found` | Unknown slug or a link not owned by the account |
| `410` | `link_expired` | The link deadline has passed |
| `410` | `link_closed` | The link was closed or reached its payment limit |
| `422` | `validation_error` | Request fields violate the link schema |
| `429` | `rate_limited` | Public resolver/prepare rate limit exceeded; honour `Retry-After` |
| `503` | `link_prepare_unavailable` | Main-site prepare proxy could not reach the API |
| `422` | `link_kind_mismatch` | A typed payment endpoint received `link_slug` for a different link kind |

## Related sections

- [Split and batch payments](split-payments.md) — preparation requests, prepared transaction response, and payouts.
- [Batch payment contract](../developers/contracts/batch-payment.md) — `pay` calldata, events, fee math, and limits.
- [Dashboard payment links](../dashboard/payment-links.md) — create links, upload split or batch CSV files, and share QR codes.
- [Endpoints](../api/endpoints.md) — the complete endpoint map and scopes.
- [Webhook payload and signature](../webhooks/payload-and-signature.md#split-and-batch-payouts) — `payouts` and delivery semantics.
