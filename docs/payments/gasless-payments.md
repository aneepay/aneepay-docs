---
title: Gasless payments
description: Let customers pay standard USDC on Polygon mainnet with one signature and no POL for gas, covering limits, endpoints, and supported errors.
---

# Gasless payments

For a standard USDC payment on Polygon mainnet, the customer pays with one
signature instead of a transaction: AneePay broadcasts the transfer and pays the
network gas.

## What is gasless

Gasless is a property of **one payment path**, not of the whole product:

| Payment | Gasless | How it is paid |
| --- | --- | --- |
| Standard (`payment_type: A`), USDC, Polygon mainnet | **Yes** | EIP-3009 signature; AneePay broadcasts and pays the gas |
| Standard (`payment_type: A`), USDT or DAI | No | `approve` + `processPayment`; the customer pays the gas in POL |
| Split (`payment_type: B`) or batch (`payment_type: D`), any token including USDC | No | `approve` + `PolygonBatchPayment.pay`; the customer pays the gas in POL |
| Sandbox (`?sandbox=yes`) | No | Amoy testnet has no gateway factory, so the standard or prepared contract path applies |
| x402 | Separate flow | The facilitator settles the signed authorization — see [x402](../x402/index.md) |

The limit comes from the token and the contract, not from a setting:

- USDT has no EIP-3009, and the product does not use Permit2 for it.
- Split and batch payments name recipients (or explicit recipient amounts), and
  that distribution is not part of the signed EIP-3009 message, so one
  signature cannot cover them.

## How the customer pays

```mermaid
sequenceDiagram
    participant C as Customer
    participant D as Hosted checkout (dApp)
    participant W as Wallet
    participant A as AneePay API
    participant G as Gateway clone
    participant L as AneePay listener
    C->>D: open checkout_url
    D->>A: GET /gasless/config (through same-origin proxy)
    A-->>D: EIP-712 message, nonce, validity window
    D->>W: eth_signTypedData_v4
    W-->>D: signature
    D->>A: POST /gasless/settle (through same-origin proxy)
    A->>G: processPaymentWithAuthorization(...)
    G-->>L: PaymentProcessed
    L-->>C: status success after 12 confirmations
```

1. You create the payment as usual with `POST /payments/` and `token: "usdc"`.
2. The customer opens `checkout_url` and connects a wallet.
3. The page shows the gasless mode up front — "sign the authorization, AneePay
   pays the network gas" — and asks the wallet to sign an EIP-712
   `TransferWithAuthorization`. There is no `approve` transaction.
4. The page submits the signature to AneePay, and the operator broadcasts
   `processPaymentWithAuthorization` to the account's gateway clone.
5. The clone sends the 0.5% fee to the fee recipient and the net amount to your
   `wallet`, then emits `PaymentProcessed`.
6. The listener confirms the event after **12 blocks** and fires your webhook,
   exactly as on the standard path.

The customer needs **no POL** on the wallet. The token balance must cover the
payment amount, and nothing else.

## One signature, one payment

The signing offer is tied to the payment and is idempotent: repeated requests
return the same `nonce` and validity window until the window expires. The
default window is **15 minutes**; after that the checkout requests a new offer
with a fresh nonce.

A payment is settled at most once. A repeated settle for an already settled
payment returns the stored transaction hash instead of broadcasting again.
`success: false` with `errorReason: "settlement_pending"` means the transaction
was broadcast but not confirmed within the timeout — retrying with the same
signature is safe.

The offer expires against the chain's block time, so a wallet that stays open
for a long time may need to sign again.

## Limits

| Limit | Value |
| --- | --- |
| Payment status | Must be `pending`; a `success` or `failed` payment has nothing to sign. |
| Payment type | Standard (`A`) only. |
| Token and network | USDC on Polygon mainnet; sandbox is not eligible. |
| Amount | Positive and at most **1000 USDC** by default. |
| Per-account volume | Up to **100 gasless payments per day** by default. |
| Rate limits | Both endpoints are rate-limited per IP (60 offers and 30 settlements per minute by default). |

Gasless depends on the AneePay operator wallet, which pays the gas and needs a
POL reserve. When the reserve is below the configured floor, settlement answers
**503 `gasless_unavailable`**, and the checkout shows an error instead of
silently switching to the transaction path. If the gasless path is disabled for
the environment, or the payment is not eligible, the checkout states that the
customer pays gas and runs the standard `approve` + `processPayment` flow.

## Endpoints

The hosted checkout consumes these endpoints through same-origin proxies on
`aneepay.com`; your backend does not call them. They are documented here for
transparency and in [ReDoc](../api/openapi-and-redoc.md).

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/gasless/config?payment_id=<uuid>` | Signing offer for an existing payment |
| POST | `/gasless/settle` | Broadcast the signed authorization |

### GET /gasless/config

```json title="response.json"
{
  "paymentId": "550e8400-e29b-41d4-a716-446655440000",
  "mode": "eip3009",
  "state": "created",
  "network": "eip155:137",
  "chainId": 137,
  "token": "0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359",
  "tokenSymbol": "USDC",
  "decimals": 6,
  "to": "0x209693Bc6afc0C5328bA36FaF03C514EF312287C",
  "value": "5000000",
  "amount": "5",
  "validAfter": 0,
  "validBefore": 1764751200,
  "nonce": "0x…",
  "capabilities": ["eip3009"],
  "typedData": {
    "domain": { "name": "USD Coin", "version": "2", "chainId": 137, "verifyingContract": "0x3c49…" },
    "types": { "EIP712Domain": [], "TransferWithAuthorization": [] },
    "primaryType": "TransferWithAuthorization",
    "message": { "from": "", "to": "0x2096…", "value": "5000000", "validAfter": 0, "validBefore": 1764751200, "nonce": "0x…" }
  }
}
```

| Field | Meaning |
| --- | --- |
| `to` | The account's gateway clone; it receives the transfer and forwards the net amount to your wallet. |
| `value` | The amount in token base units (`amount × 10^decimals`), as a string. |
| `validAfter` / `validBefore` | Unix seconds; the authorization is valid inside this window. |
| `nonce` | Single-use 32-byte value from the token's EIP-3009 rules. |
| `typedData` | Ready for `eth_signTypedData_v4`; `message.from` is left empty for the wallet to fill in. |

### POST /gasless/settle

```json title="request.json"
{
  "paymentId": "550e8400-e29b-41d4-a716-446655440000",
  "mode": "eip3009",
  "authorization": {
    "from": "0x…",
    "to": "0x209693Bc6afc0C5328bA36FaF03C514EF312287C",
    "value": "5000000",
    "validAfter": 0,
    "validBefore": 1764751200,
    "nonce": "0x…"
  },
  "signature": "0x…"
}
```

```json title="response.json"
{
  "paymentId": "550e8400-e29b-41d4-a716-446655440000",
  "success": true,
  "state": "settled",
  "transaction": "0x…",
  "payer": "0x…",
  "errorReason": null
}
```

`success` describes the broadcast only. The payment status changes when the
listener sees `PaymentProcessed` and the 12 confirmations elapse.

## Errors

| Status | `code` | When |
| --- | --- | --- |
| `404` | `payment_not_found` | No payment with this `payment_id`. |
| `409` | `gasless_not_available` | Sandbox, split or batch payment, non-USDC token, network without a gateway, or gasless disabled. |
| `409` | `payment_not_pending` | The payment is already `success` or `failed`. |
| `422` | `amount_not_supported` | The amount is missing, not positive, not representable in base units, or above the limit. |
| `409` | `gasless_offer_missing` | The signing window expired or no offer was requested; request the config again. |
| `409` | `authorization_mismatch` | `to`, `value`, `nonce`, or the window do not match the offer. |
| `409` | `authorization_expired` | The validity window no longer covers the current block time. |
| `409` | `authorization_already_used` | The nonce was already spent at the token. |
| `400` | `invalid_signature` | The signature does not recover to the payer. |
| `402` | `insufficient_funds` | The payer's token balance is below the authorized value. |
| `503` | `gasless_unavailable` | The operator is out of gas reserve or the gasless service is unreachable. |

Transport errors use the shared problem+json envelope — branch on `code`, as
described in [Errors](../errors/index.md).

## What does not change

- The fee stays **flat 0.5%**, deducted on-chain by the same contract logic.
- Funds still go payer → contract → your wallet; AneePay never holds them.
- Confirmation, webhooks, statuses, refunds, and the reconciliation model are
  the same as for any other payment — see
  [Payment lifecycle](../getting-started/payment-lifecycle.md).

## Related sections

- [Hosted checkout and dApp](checkout-and-dapp.md) — what the customer sees on the payment page.
- [Networks, tokens, and fees](networks-tokens-fees.md) — who pays gas per token.
- [Split and batch payments](split-payments.md) — why prepared multi-recipient payments always use a transaction.
- [Payment links](payment-links.md) — linked payments are also paid by the customer's wallet.
- [x402 gateway and Factory](../developers/contracts/x402-gateway.md) — the clone that settles both x402 and gasless payments.
