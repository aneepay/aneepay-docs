---
title: Split and batch payments
description: Distribute one payment across up to 100 recipients using split and batch payments, covering request bodies, fee math, rules, and webhooks.
---

# Split and batch payments

Split and batch payments distribute one payment across up to 100 recipients
through the `PolygonBatchPayment` contract. A **split** specifies basis-point
shares of one total; a **batch** specifies each recipient's explicit gross
amount. The API prepares an unsigned transaction for the customer's wallet —
it never signs or broadcasts it.

| Kind | Endpoint | Payment type | Input |
| --- | --- | --- | --- |
| Split | `POST /payments/split/` | `B` (Splits Payment) | `amount` + `shares` in basis points |
| Batch | `POST /payments/batch/` | `D` (Batch Payment) | `recipients` with explicit gross `amount` per address |

Both endpoints require `Authorization: Bearer ak_...` with the
`payments:write` scope, accept optional `Origin` and `?sandbox=yes`, and return
`200` with a prepared payment.

## Request body

Common fields:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `token` | string | **Yes** | `usdt`, `usdc`, or `dai` (Amoy accepts `usdc` only) |
| `network` | string | **Yes** | `polygon` or `amoy` |
| `deadline` | ISO-8601 | **Yes** | UTC timestamp in the future and at most 30 days ahead |
| `description` | string | No | Free-form, maximum 255 characters |
| `link_slug` | string | No | Optional payment link slug; link parameters override the body |

Split additional fields:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `amount` | decimal string | **Yes** | Positive total amount; at most the token's decimal places |
| `shares` | array | **Yes** | 1..100 objects `{address, bps}`; each `bps` is 1..10000 and the sum is exactly 10000 |

Batch additional fields:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `recipients` | array | **Yes** | 1..100 objects `{address, amount}` with a positive explicit gross amount |

For both endpoints, addresses are `0x` + 40 hex characters, normalized to
lowercase, and may not be the zero address. Duplicate recipients are allowed.
Amounts with more fractional digits than the token supports are rejected with
`422 invalid_amount_precision` without rounding.

## Examples

```bash title="Prepare a split payment"
curl -X POST "https://api.aneepay.com/payments/split/" \
  -H "Authorization: Bearer $ANEEPAY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": "19.50",
    "token": "usdt",
    "network": "polygon",
    "deadline": "2026-12-31T12:00:00Z",
    "description": "Order #123456",
    "shares": [
      {"address": "0x1111111111111111111111111111111111111111", "bps": 7000},
      {"address": "0x2222222222222222222222222222222222222222", "bps": 3000}
    ]
  }'
```

```bash title="Prepare a batch payment"
curl -X POST "https://api.aneepay.com/payments/batch/" \
  -H "Authorization: Bearer $ANEEPAY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "token": "usdt",
    "network": "polygon",
    "deadline": "2026-12-31T12:00:00Z",
    "description": "Payout split",
    "recipients": [
      {"address": "0x1111111111111111111111111111111111111111", "amount": "10.00"},
      {"address": "0x2222222222222222222222222222222222222222", "amount": "9.50"}
    ]
  }'
```

## Prepared response

Both endpoints return the same shape:

```json title="prepared.json"
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "operation_id": 113061485076795729395048582581608404992,
  "status": "prepared",
  "transaction": {
    "to": "0x0ECd0410d16Cac80e92402Ba06a14c968E74FBD5",
    "data": "0x...",
    "value": "0",
    "chain_id": 137
  },
  "preview": {
    "total": "19.50",
    "fee": "0.0975",
    "net": "19.4025",
    "recipients": [
      {"address": "0x1111111111111111111111111111111111111111", "amount": "13.65", "net": "13.58175"},
      {"address": "0x2222222222222222222222222222222222222222", "amount": "5.85", "net": "5.82075"}
    ]
  },
  "link_slug": null
}
```

| Field | Meaning |
| --- | --- |
| `id` | Payment UUID; also used by `GET /payments/{id}` and `checkout_url` |
| `operation_id` | `int(id)`, encoded as `uint128` in the transaction |
| `status` | `prepared` until the customer pays |
| `transaction` | Unsigned call to `PolygonBatchPayment.pay(operationId, token, deadline, recipients, amounts)`; `to` is the network's Batch contract, `value` is always `"0"` |
| `preview` | Total, 0.5% fee, net, and each recipient's gross and net amounts; matches the contract math |
| `link_slug` | Present only when the payment was prepared from a payment link |

The API also adds the preparation result to `payment_details` along with
`kind` (`split` or `batch`), `recipients`, and, for split payments, `shares`.
The payment status is `prepared` in both the API and the hosted dApp until the
wallet broadcasts the transaction.

## What happens on-chain

The customer's dApp shows the breakdown, approves the total, and calls
[`PolygonBatchPayment.pay`](../developers/contracts/batch-payment.md):

1. The contract validates the operation id, token, arrays, recipient limit,
   deadline, and non-zero recipient amounts before any transfer.
2. It pulls `total = sum(amounts)` from the payer once with `safeTransferFrom`.
3. It deducts the fee `total × 50 / 10000` (0.5%, rounded down) and sends it to
   the fee recipient when non-zero.
4. It pays each recipient its proportional net amount; the last recipient
   receives the remaining net, absorbing rounding. The contract holds no funds.
5. It emits `PaymentReceived(operationId, payer, token, totalAmount,
   feeAmount, netAmount, recipientCount, payloadHash)` where `payloadHash =
   keccak256(abi.encode(recipients, amounts))`, plus one `RecipientPaid` event
   per recipient — including recipients whose computed net amount is zero.

For a split, the API computes the gross amount per recipient from
`amount × bps / 10000` (the last recipient receives the remainder in base
units), then validates that every computed gross amount is positive. The
contract itself only sees explicit gross amounts.

### Sandbox

Amoy is supported with test USDC and the Amoy Batch contract
(`0x3125e52b76a689E05383f63dAf6080f73E0133Ad`). When a deployment has no
contract address configured for the selected network, the request returns
`422 split_sandbox_unsupported` or `422 batch_sandbox_unsupported` for sandbox
and `503 split_payment_unavailable` or `503 batch_payment_unavailable` outside
sandbox.

### Gas

Split and batch payments are **never gasless**, including USDC. The customer's
wallet sends `approve` and `pay` and pays gas in POL. EIP-3009 does not cover a
recipient list, so one signature cannot settle these payments. See
[Gasless payments](gasless-payments.md).

## Status and webhooks

`GET /payments/{id}` returns `payment_type: "B"` for splits and `"D"` for
batch payments. After confirmation `payment_details` contains `fee`,
`net_amount`, `recipients` (with gross and net amounts), and `payouts`
(`[{address, amount}]` with each recipient's net amount). The webhook for a
confirmed split or batch payment is one event with the optional `payouts`
array — recipients are not notified individually. See
[Webhook payload and signature](../webhooks/payload-and-signature.md#split-and-batch-payouts).

The customer's dApp verifies the receipt's `PaymentReceived` event against the
prepared operation id, token, amounts, fee, net, recipient count, and payload
hash, then polls the status endpoint until the listener reaches the required
confirmation depth. Batch payments have no on-chain replay guard; payment links
reuse or lock prepared payments, and every custom client must check payment
status before broadcasting or retrying. Always fulfill from the webhook or a
confirmed status poll, not from the browser redirect.

## Payment links

Payment links can use `kind: standard`, `split`, or `batch`. A split link
stores `amount` and `shares`; a batch link stores `recipients`. The public link
page calls `POST /links/{slug}/prepare`, which creates or reuses a prepared
payment with the link parameters and returns the same prepared response (with
`link_slug` set). See [Payment links](payment-links.md).

## Rules and limits

| Rule | Value |
| --- | --- |
| Recipients | 1..100 (`MAX_RECIPIENTS = 100`) |
| Split shares | Positive integers, sum exactly 10000 basis points |
| Batch amounts | Explicit positive gross amounts with token precision |
| Deadline | Future and at most 30 days ahead |
| Addresses | Non-zero EVM addresses; duplicates allowed |
| Fee | 0.5% of total, calculated on-chain and rounded down |
| Rounding | Last recipient receives the remaining net amount |
| Replay guard | None on-chain; guard in the dApp or custom client |
| Contract | `PolygonBatchPayment` on Polygon 137 or Amoy 80002 |

## Errors

| Status | Code | When |
| --- | --- | --- |
| `401` | `invalid_api_key` | Missing, malformed, unknown, or revoked API key |
| `403` | `ip_not_allowed` | Client IP is outside the key's allowlist |
| `403` | `scope_denied` | Key lacks `payments:write` |
| `403` | `account_not_safe` | Web account flagged `is_safe: false` outside sandbox |
| `403` | `domain_mismatch` | `Origin` does not match a web account's domain |
| `404` | `payment_not_found` | Unknown payment id when reading status |
| `413` | `payload_too_large` | Request body exceeds 1 MiB |
| `422` | `validation_error` | Schema violation, bad addresses, share sum not 10000, deadline out of range, or a computed share is zero |
| `422` | `invalid_amount_precision` | Amount has more decimal places than the token supports |
| `422` | `invalid_amount` | Amount or a computed recipient share is not positive |
| `422` | `unsupported_token` | Token is not supported on the selected network |
| `422` | `link_kind_mismatch` | `link_slug` belongs to a different link kind |
| `404` | `link_not_found` | `link_slug` does not exist |
| `410` | `link_expired` / `link_closed` | Linked payment is no longer usable |
| `422` | `split_sandbox_unsupported` / `batch_sandbox_unsupported` | Sandbox contract is not configured for the network |
| `500` | `split_payment_error` / `batch_payment_error` | Unclassified preparation failure |
| `503` | `split_payment_unavailable` / `batch_payment_unavailable` | Contract is not configured for the network |

## Related sections

- [Batch payment contract](../developers/contracts/batch-payment.md) — function signature, events, errors, and fee math.
- [Payment links](payment-links.md) — reusable links that prepare split, batch, or standard payments.
- [Hosted checkout and dApp](checkout-and-dapp.md) — how the customer confirms the prepared transaction.
- [Status and polling](status-and-polling.md) — `payment_type`, `payment_details`, and confirmation polling.
- [Webhook payload and signature](../webhooks/payload-and-signature.md#split-and-batch-payouts) — `payouts` and idempotency.
