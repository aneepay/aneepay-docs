---
title: Status and polling
description: Read a payment with GET /payments/{id}, understand success, pending, and failed responses, and poll status safely from your backend.
---

# Payment status and polling

`GET /payments/{id}` returns the current state of one payment. It is
**public by design**. No API key is required, because a payment's `id`
is not a secret: it is bijectively derivable from the on-chain
`operation_id`. Use it as a status source and as a fallback when webhooks are
unavailable.

## Request

```bash title="Terminal"
curl "https://api.aneepay.com/payments/<payment-id>"
```

No API key is required. The path parameter is the payment id returned by
`POST /payments/`.

## Response

```json title="response.json"
{
  "id": "3f8a1c2e-9b4d-4e6f-8a1c-2e9b4d4e6f8a",
  "payment_type": "A",
  "payment_type_display": "Standard Payment",
  "status": "pending",
  "status_display": "Pending",
  "is_confirmed": false,
  "created_at": "2026-04-15T10:30:00Z",
  "confirmed_at": null,
  "payment_details": {
    "amount": "19.50",
    "token": "usdt",
    "network": "polygon",
    "description": "Order #12345"
  }
}
```

| Field | Description |
| --- | --- |
| `id` | Payment UUID. |
| `payment_type` | `A` (Standard), `B` (Splits), `C` (Confirmed), or `D` (Batch). Base fulfillment decisions on `status`, not on `payment_type`. |
| `payment_type_display` | Human-readable label ("Standard Payment", "Splits Payment", "Confirmed Payment", "Batch Payment"). |
| `status` | `prepared` \| `pending` \| `success` \| `failed` \| `cancelled`. `prepared` means the API returned an unsigned split or batch transaction and the wallet has not confirmed it yet. `cancelled` exists for administrative/manual corrections and is never produced by the payment flow; treat it as terminal and do not fulfil. |
| `status_display` | Human-readable label. |
| `is_confirmed` | `true` once the payment is finalized on-chain. |
| `created_at` | ISO-8601 creation time (UTC). |
| `confirmed_at` | ISO-8601 confirmation time, or `null`. |
| `payment_details` | Provider metadata; **schema varies by `payment_type`**. Commonly: `amount`, `token`, `network`, `description`. Prepared split and batch payments add `deadline`, `operation_id`, `transaction`, `preview`, `recipients` (gross and net per address), and `kind`; split payments also include `shares`, and linked payments include `link_slug`/`link_id`. After success `fee`, `net_amount`, and `payouts` (`[{address, amount}]`) are added for split and batch payments. x402-settled payments carry **only** an `x402` object (`amount_atomic`, `fee_atomic`, `net_atomic`, `payTo`, `state`, plus `transaction` once broadcast) — no `amount`/`token`/`network`/`description` keys at all, so read those from the settlement response instead. |

## Success example

```json title="response.json"
{
  "id": "3f8a1c2e-9b4d-4e6f-8a1c-2e9b4d4e6f8a",
  "payment_type": "A",
  "payment_type_display": "Standard Payment",
  "status": "success",
  "status_display": "Success",
  "is_confirmed": true,
  "created_at": "2026-04-15T10:30:00Z",
  "confirmed_at": "2026-04-15T10:35:00Z",
  "payment_details": {
    "amount": "19.50",
    "token": "usdt",
    "network": "polygon",
    "description": "Order #12345",
    "fee": "0.097500",
    "net_amount": "19.402500"
  }
}
```

`fee` and `net_amount` appear only after on-chain confirmation — they are not
known at creation time (see [fees](networks-tokens-fees.md)).

## Polling

The webhook to `status_url` is the primary channel
([Webhooks](../webhooks/overview.md)); polling is the fallback:

```python title="poll_status.py" linenums="1"
import time
import requests

TERMINAL = {"success", "failed"}

def wait_for_payment(payment_id: str, timeout: float = 300.0, interval: float = 3.0) -> str:
    deadline = time.monotonic() + timeout
    while time.monotonic() < deadline:
        status = requests.get(
            f"https://api.aneepay.com/payments/{payment_id}", timeout=10
        ).json()["status"]
        if status in TERMINAL:
            return status
        time.sleep(interval)
    raise TimeoutError(f"Payment {payment_id} still not terminal")
```

Guidance:

- Poll until `status` is terminal (`success`/`failed`); `prepared` means the
  customer has not submitted the prepared split/batch transaction yet, and
  `pending` can last for the
  [confirmation window](../getting-started/payment-lifecycle.md) (12 blocks
  by default) after the customer's transaction lands.
- A few seconds of interval is enough on Polygon; do not hammer the endpoint.
- **Never fulfill based on the customer's browser redirect** — fulfill on a
  verified webhook or this endpoint.

## Lightweight status endpoint on the main site

The hosted checkout and dApp pages poll a smaller endpoint on `aneepay.com`,
which you can use the same way:

| Method | Path | Auth |
| --- | --- | --- |
| `GET` | `https://aneepay.com/payments/{payment_id}/status/` | none |

```json title="status.json"
{
  "id": "3f8a1c2e-9b4d-4e6f-8a1c-2e9b4d4e6f8a",
  "status": "success",
  "confirmed": true,
  "network": "polygon",
  "is_sandbox": false
}
```

- Five fields only: `id`, `status`, `confirmed`, `network`, `is_sandbox`.
- **120 requests per minute per IP**; above that it answers `429` with
  `{"detail": "Too many requests"}`.
- Answers `Cache-Control: no-store`; an unknown payment UUID is `404`.
- `network` falls back to `amoy` for sandbox payments and `polygon` otherwise
  when the stored payload has no `network` key.

## Errors

| Status | `code` | When |
| --- | --- | --- |
| `404` | `payment_not_found` | Unknown payment UUID. |
| `422` | `validation_error` | Path parameter is not a valid UUID. |
| `429` | `rate_limited` | More than 600 requests per minute from one IP. Honour `Retry-After`. |
| `413` | `payload_too_large` | The request body exceeds 1 MiB (enforced on `GET` too). |
| `500` | `internal_error` | Server-side error. |

This endpoint never returns `401 invalid_api_key`: no key is required. The
account-scoped [payments list](reconciliation.md) does require a key with
`payments:read`.

## Sandbox

For sandbox payments (`?sandbox=yes`), `payment_details.network` is `amoy` and
the corresponding webhook carries `network: "amoy"` plus `is_sandbox: true`.
Do not fulfill real orders in that case — see [Sandbox](../sandbox.md).

## Related sections

- [Payment lifecycle](../getting-started/payment-lifecycle.md) — states and finality.
- [Split and batch payments](split-payments.md) — `prepared`, `preview`, and payout details.
- [Payment links](payment-links.md) — link status and prepared payments.
- [Reconciliation](reconciliation.md) — bulk listing per account.
- [Security and privacy](security-and-privacy.md) — why this endpoint is public.
