---
title: Reconciliation
description: Reconcile AneePay payments with account listing, API CSV reports, dashboard exports, and a practical workflow to keep your order book in sync.
---

# Reconciliation

Webhooks remain the primary channel for keeping your order book in sync with
the chain. The API and the dashboard add exports for gaps, audits, and finance:
a paginated JSON list per account, CSV reports for payments and ledger
entries, and the matching dashboard downloads.

## List account payments

`GET /accounts/{account_id}/payments` returns payments for one account,
newest first.

!!! note "The key must belong to the account in the path"
    `GET /accounts/{account_id}/payments` requires an API key with the
    `payments:read` scope. The account used by the request comes from the key,
    so the key must belong to `account_id` in the path: a key from a different
    account fails with `403 account_id_mismatch`. Keep the key server-side and
    do not log it.

### Query parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | integer | `1` | Page number. |
| `limit` | integer | `20` | Items per page, `1`-`100`. Values above 100 fail with `422 validation_error`. |
| `type` | string | — | `A` (Standard), `B` (Splits), or `C` (Confirmed). |
| `status` | string | — | `pending`, `success`, `failed`, or `cancelled`. |
| `created_from` | ISO-8601 | — | Creation time, from (naive timestamps are treated as UTC). Invalid values fail with `422`. |
| `created_to` | ISO-8601 | — | Creation time, to. Invalid values fail with `422`. |
| `amount_from` | decimal | — | Minimum amount (`> 0`). |
| `amount_to` | decimal | — | Maximum amount (`> 0`). |

Sorting is always **descending by `created_at`** (newest first). A payment list
for an account with no payments returns an empty `items` array with `total: 0`.

### Example requests

```bash title="Terminal"
# First page
curl "https://api.aneepay.com/accounts/<account-id>/payments" \
  -H "Authorization: Bearer $ANEEPAY_API_KEY"

# Successful payments, 50 per page
curl "https://api.aneepay.com/accounts/<account-id>/payments?status=success&limit=50" \
  -H "Authorization: Bearer $ANEEPAY_API_KEY"

# Split payments since April 1
curl "https://api.aneepay.com/accounts/<account-id>/payments?type=B&created_from=2026-04-01T00:00:00" \
  -H "Authorization: Bearer $ANEEPAY_API_KEY"
```

### Response

```json title="response.json"
{
  "items": [
    {
      "id": "3f8a1c2e-9b4d-4e6f-8a1c-2e9b4d4e6f8a",
      "payment_type": "A",
      "payment_type_display": "Standard Payment",
      "status": "success",
      "status_display": "Success",
      "is_confirmed": true,
      "created_at": "2026-04-15T10:30:00Z",
      "confirmed_at": "2026-04-15T10:35:00Z",
      "amount": "100.50",
      "token": "usdt",
      "network": "polygon",
      "description": "Order #12345"
    }
  ],
  "total": 150,
  "page": 1,
  "limit": 20,
  "has_next": true
}
```

`total` is the full count under the current filters; iterate while
`has_next` is `true`.

The list is a summary projection: `amount`, `token`, `network`, and
`description` are top-level fields here, unlike the nested `payment_details`
object returned by [`GET /payments/{id}`](status-and-polling.md).

## CSV reports in the API

Two authenticated endpoints export the full filtered set as CSV for an
account:

| Endpoint | Content |
| --- | --- |
| `GET /accounts/{account_id}/reports/payments.csv` | Payment rows with `payment_id`, status, amount, fee, net, token, network, and on-chain fields when stored |
| `GET /accounts/{account_id}/reports/ledger.csv` | Ledger rows with gross, fee, net, token, `tx_hash`, chain ID, and the linked payment |

Both endpoints require an API key with the `reports:read` scope. The key's
account must equal `account_id` in the path, otherwise the request fails with
`403 account_id_mismatch`. Keep the key server-side; the URL is not a public
capability.

### Report query parameters

Both report endpoints accept the same optional filters.

| Parameter | Type | Description |
| --- | --- | --- |
| `created_from` | ISO-8601 | Period start, inclusive; naive timestamps are treated as UTC. For `ledger.csv`, matches `occurred_at`; for `payments.csv`, matches `created_at`. |
| `created_to` | ISO-8601 | Period end, inclusive. Invalid timestamps fail with `422`. |
| `token` | string | Token symbol: `usdt`, `usdc`, or `dai` (lowercase). Other values fail with `422`. |
| `status` | string | Payment status: `prepared`, `pending`, `success`, `failed`, or `cancelled`. |

The response is the full matching set: there is no pagination and no row cap.
Narrow the period, token, or status when the account has many payments.

### Report example requests

```bash title="Terminal"
# Payments for January 2026
curl "https://api.aneepay.com/accounts/<account-id>/reports/payments.csv?created_from=2026-01-01&created_to=2026-01-31" \
  -H "Authorization: Bearer $ANEEPAY_API_KEY" \
  -o payments.csv

# Successful USDT ledger entries for January 2026
curl "https://api.aneepay.com/accounts/<account-id>/reports/ledger.csv?created_from=2026-01-01&created_to=2026-01-31&token=usdt&status=success" \
  -H "Authorization: Bearer $ANEEPAY_API_KEY" \
  -o ledger.csv
```

### Payments CSV columns

`ID`, `Created At`, `Confirmed At`, `Status`, `Type`, `Amount`, `Token`,
`Network`, `Description`, `Fee`, `Net Amount`, `Tx Hash`, `Chain ID`,
`Is Sandbox`

`ID` is the `payment_id`. `Fee`, `Net Amount`, `Tx Hash`, and `Chain ID` come
from `payment_details` and are empty when the field is not stored yet, for
example on a pending payment. `Type` is the single-letter payment type code.

### Ledger CSV columns

`ID`, `Occurred At`, `Operation`, `Payment ID`, `Status`, `Gross`, `Fee`,
`Net`, `Token`, `Tx Hash`, `Chain ID`

A ledger entry is recorded atomically with the payment confirmation, when the
payment becomes `success`. `Occurred At` is the confirmation time, `Gross` is
the payment amount, `Fee` is the platform fee, and `Net` is `amount` minus
`fee`. `Operation` is `payment` for a confirmed payment. `ID` identifies the
ledger entry; `Payment ID` links it to the payment row.

## CSV files in the dashboard

The merchant dashboard (passwordless login) offers two downloads on the
Payments tab, both applying the current filters and scoped to your own
accounts only:

| Download | Endpoint | File |
| --- | --- | --- |
| **Export CSV** | `GET /dashboard/payments/export/` | `payments_YYYY-MM-DD.csv` |
| **Export ledger CSV** | `GET /dashboard/ledger/export/` | `ledger_YYYY-MM-DD.csv` |

Both endpoints are session-authenticated and return `text/csv; charset=utf-8`
with a UTF-8 BOM. They export the **entire filtered set** (no pagination) and
escape formula-like cells with a leading `'`. Rate limit: 60 requests per
minute per client IP per endpoint → `429`. More than **10 000** rows →
`413` with no file generated. Invalid filters → `400`.

The dashboard ledger CSV has `Occurred At`, `Operation`, `Payment ID`,
`Status`, `Gross`, `Fee`, `Net`, `Token`, `Tx Hash`, `Chain ID`, and
`Account` columns: it uses the account display name in place of the ledger
entry `ID` returned by the API report.

## Reconciliation workflow

1. **Primary:** process every webhook idempotently by `event_id`
   ([delivery and retries](../webhooks/delivery-retries-idempotency.md)).
2. **Gap filling:** once a day (or after incidents), page through
   `GET /accounts/{account_id}/payments?status=success&created_from=…` and
   compare against orders you still have open.
3. **Match keys:** use `operation_id` to match webhook and on-chain data to
   your order; use `id` for AneePay-side references. Amounts come as strings —
   compare with decimal arithmetic, never floats
   ([amounts](amounts-rounding-and-limits.md)).
4. **Exports:** pull `payments.csv` or `ledger.csv` for an accounting period
   from the API, or download the same reports from the dashboard. In the
   ledger, the sum of `Gross` rows for a period equals the sum of successful
   payments for that period.

!!! warning "Sandbox payments"
    Webhooks for sandbox payments carry `is_sandbox: true` and `network:
    "amoy"`. Keep them out of production ledgers — see [Sandbox](../sandbox.md).

## Related

- [Status and polling](status-and-polling.md) — single-payment reads.
- [Webhooks](../webhooks/overview.md) — the primary status channel.
- [Payments and export](../dashboard/payments-and-export.md) — dashboard
  filters and CSV downloads.
