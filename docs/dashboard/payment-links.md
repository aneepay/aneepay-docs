---
title: Payment links
description: Create and manage reusable payment links on the dashboard, review link lists and public link pages, and understand link limits and behavior.
---

# Payment links

The **Payment Links** page at `/dashboard/links/` creates and manages reusable
public payment links for your accounts. A link fixes the payment kind, token,
network, amount or recipients, deadline, and usage limit; customers open its
`/p/<slug>` URL to pay.

You must be signed in to the dashboard. The page shows only links owned by
your accounts.

## Create a link

Open **Payment Links** and fill in **Create a payment link**:

| Field | Required | Rules |
| --- | --- | --- |
| **Account** | Yes | One of your merchant accounts |
| **Kind** | Yes | `Standard`, `Split`, or `Batch` |
| **Cardinality** | Yes | `One`, `Several`, or `Unlimited`; defaults to `One` |
| **Max payments** | For `Several` | Integer from 1 to 10000; ignored for other cardinalities |
| **Token** | Yes | `USDT`, `USDC`, or `DAI`; Amoy accepts `USDC` only |
| **Network** | Yes | `Polygon` or `Amoy` |
| **Deadline** | Yes | Future date and time, at most 30 days ahead |
| **Description** | No | Up to 255 characters |
| **Amount** | For `Standard` or `Split` | Positive decimal string with at most the token's decimals (6 for USDT/USDC, 18 for DAI) |
| **Split shares (CSV)** | For `Split` | Semicolon-separated CSV of `wallet;bps` rows |
| **Batch recipients (CSV)** | For `Batch` | Semicolon-separated CSV of `wallet;amount` rows |

Fields that do not apply to the selected kind are hidden and rejected. After a
successful submit the dashboard shows **Payment link created** and returns to
the list.

### Split shares CSV

Each row contains a non-zero EVM wallet and its share in basis points:

```text title="shares.csv"
wallet;bps
0x1111111111111111111111111111111111111111;7000
0x2222222222222222222222222222222222222222;3000
```

- At least one row and at most 100 recipient rows.
- Basis points are positive integers; the total must be exactly 10000.
- Include your account wallet among the recipients when the merchant should
  receive part of the payment.
- The first row may be a header named `wallet`, `address`, `кошелек`, or
  `кошелёк`; otherwise all rows are data rows.
- Blank lines are skipped.

### Batch recipients CSV

Each row contains a non-zero EVM wallet and its gross amount:

```text title="recipients.csv"
wallet;amount
0x1111111111111111111111111111111111111111;10.00
0x2222222222222222222222222222222222222222;9.50
```

- At least one row and at most 100 recipient rows.
- Amounts are positive and may use either `.` or `,` as the decimal separator;
  they must fit the token's decimal places. Extra decimal places are rejected,
  not rounded.
- Include your account wallet among the recipients when the merchant should
  receive part of the payment.
- The header rule is the same as for split shares.

CSV files must be UTF-8 encoded (a BOM is accepted), no larger than 64 KiB,
and have exactly two semicolon-separated columns per row. Addresses are
normalized to lowercase and the zero address is rejected.

## Link list

| Column | Meaning |
| --- | --- |
| Link slug and QR | `slug` links to `/p/<slug>`. The private QR image is served from `/dashboard/links/<slug>/qr.png` and cached for one hour |
| Kind | Standard, split, or batch |
| Status | Active, expired, or closed |
| Token / network | Fixed payment asset and network |
| Deadline | The link's expiry time in local time |
| Payments | Number of successful payments |
| Close | Button shown for active links |

Use the status filter and pagination (10 links per page). **Close** posts to
`/dashboard/links/<slug>/close/`, marks the link closed, and returns to the
list with **Payment link closed**. Closing an already closed link is
idempotent. The link parameters themselves are immutable — create a new link
to change them.

## Public link page

Sharing `/p/<slug>` gives the customer the payment page:

- The main site checks the link and redirects to `/pay/?link=<slug>`.
- An active link renders the dApp-style preview with the amount, fee and net
  breakdown, recipient list when present, token, network, deadline, and a QR
  code, plus **Open payment page** on `/p/<slug>`.
- An expired or closed link shows a **Payment link unavailable** page with
  HTTP 410. An unknown slug returns 404. Public link pages send
  `Cache-Control: no-store`.
- Clicking **Pay** asks the same-origin proxy `/links/<slug>/prepare/` to
  prepare a payment, then the customer's wallet sends `approve` and
  [`PolygonBatchPayment.pay`](../developers/contracts/batch-payment.md). The
  customer pays gas in POL, including for USDC links.

## Limits and behaviour

| Rule | Value |
| --- | --- |
| Link kinds | `standard`, `split`, `batch` |
| Maximum recipients | 100 |
| Maximum deadline | 30 days ahead |
| Cardinality | `one` (one successful payment), `several` (up to `max_payments`), `unlimited` |
| Prepare proxy rate limit | 30 requests per minute per IP (`link_prepare`) |
| Prepare proxy timeout | 10 seconds; failure returns `503 link_prepare_unavailable` |
| Resolver and prepare reuse | Reuses the latest prepared payment for the link before creating another |

A link closes lazily when its successful payment count reaches the limit, or
expires when the deadline passes. Both states are persisted the next time the
link is resolved or prepared.

## Related sections

- [Payment links API and customer flow](../payments/payment-links.md) — fields, status values, endpoints, and errors.
- [Batch payment contract](../developers/contracts/batch-payment.md) — what the prepared transaction calls.
- [Split and batch payments](../payments/split-payments.md) — payloads, transaction responses, and payout webhooks.
- [Dashboard overview](overview.md) — navigation and the other dashboard pages.
- [Endpoints](../api/endpoints.md) — all Payment Links API routes and scopes.
