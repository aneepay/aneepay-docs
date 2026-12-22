---
title: Product overview
description: Learn the AneePay payment model, actors, hosted checkout flow, on-chain settlement, supported networks and tokens, and platform boundaries.
---

# Product overview

This page explains the AneePay payment model: where money moves, what the smart
contract does, what hosted checkout is, and what the product deliberately does
not do.

## The model in one paragraph

Your backend creates a payment through the JSON API. The customer is redirected
to a hosted checkout page, confirms the payment in their wallet — a signature
for standard USDC, a transaction otherwise — and the smart contract sends the
amount, minus a flat 0.5% fee, straight to your EVM wallet. AneePay never touches
the funds: there is no balance to withdraw, no custody, and no counterparty risk
on our side.

## Actors

| Actor | Role |
| --- | --- |
| Your backend | Creates payments (`POST /payments/`) with an API key, receives webhooks, reconciles. |
| Customer | Pays from their own wallet (any EIP-1193/EIP-6963 wallet, including MetaMask) on the hosted page. |
| Hosted checkout (dApp) | AneePay-hosted page at `checkout_url`: QR code, MetaMask deep link, network switching, calls the contract. |
| Smart contract (`PolygonStandardPayment`) | Deducts the 0.5% fee on-chain and transfers the net amount to your wallet atomically. Emits `PaymentProcessed`. |
| AneePay | Confirms the on-chain payment, updates its status, and delivers the signed webhook to your `status_url`. |

## Payment flow

1. Your backend creates a payment: `POST /payments/`.
2. The API returns `id`, `operation_id`, `status: pending`, and `checkout_url`.
3. You redirect the customer to `checkout_url`.
4. The customer confirms the payment in their wallet. For a standard USDC
   payment on Polygon mainnet this is a signature (gasless, AneePay pays the
   gas); otherwise the dApp calls
   `processPayment(operationId, token, amount, recipient)` on the contract.
5. The contract deducts the 0.5% fee and transfers the net amount to your
   wallet, then emits `PaymentProcessed`.
6. AneePay receives the event, waits for confirmation, sets the payment
   status to `success`, and sends a signed webhook to your `status_url`.
7. The dApp redirects the customer's browser to your `success_url` or
   `fail_url`. You track the authoritative status from a webhook or API polling.

```mermaid
sequenceDiagram
    participant M as Your backend
    participant F as AneePay API
    participant C as Smart contract
    participant A as AneePay
    participant W as Customer wallet
    M->>F: POST /payments/ (Bearer API key)
    F-->>M: {id, operation_id, status=pending, checkout_url}
    M->>W: redirect to checkout_url
    W->>C: processPayment(...)
    C-->>C: fee 0.5% → platform, net → merchant wallet
    C-->>A: PaymentProcessed event
    A-->>M: webhook POST status_url (HMAC-SHA256)
    W-->>M: redirect to success_url / fail_url
```

## The role of the contract

The contract is the only component that moves money:

- `calculateAmounts(amountWei)` computes `feeAmount = amountWei * 0.5 / 100`
  and `netAmount = amountWei - feeAmount` with basis-point precision.
- `processPayment()` performs both transfers atomically: fee → platform,
  net amount → your wallet. If either transfer fails, the whole transaction
  reverts — there are no partial settlements.
- The contract emits `PaymentProcessed` with `operationId`, sender, recipient,
   token, amount, `feeAmount`, and `netAmount`. AneePay uses that event to
   confirm the payment.

Contracts are built with OpenZeppelin (`ReentrancyGuard`, `Pausable`,
`SafeERC20`), and verified source is published on Polygonscan. Gas is paid by
the customer on the transaction paths; a standard USDC payment is gasless, and
AneePay pays its gas. The 0.5% is the only platform fee — see
[Gasless payments](../payments/gasless-payments.md).

## Hosted checkout

You never build a payment page. `checkout_url` renders a ready-made page that:

- shows a QR code and a MetaMask deep link;
- discovers the wallet with EIP-6963 multi-provider discovery (fallback to
  `window.ethereum`);
- switches the customer to the right network (Polygon 137 or Amoy 80002);
- for standard USDC on Polygon mainnet, asks for one signature and settles
  gaslessly; otherwise checks balance and allowance and submits the transaction;
- redirects the customer to your `success_url` or `fail_url`.

The authoritative confirmation still comes to **your** backend — with the signed
webhook or by polling `GET /payments/{id}`.

## What AneePay does not do

!!! danger "Non-features"
    These are not limitations to work around — they are absent by design.

- **No refunds — full or partial.** AneePay is non-custodial: once a payment is
  `success`, the funds are in the merchant wallet and AneePay cannot take them
  back. Customers must contact the recipient merchant, who can return an
  agreed amount from their own wallet — see
  [Refunds and non-features](../payments/refunds-cancellations-and-non-features.md).
- **No geo-blocking.** AneePay does not restrict payments or hosted checkout by
  the customer's country, region, or IP address. Implement any restrictions on
  your side — see [Geo-blocking](../payments/geoblocking.md).
- **No customer cancellation.** There is no cancel API, no cancel button, no
  cancellation webhook. If the customer does not pay, the payment stays
  `pending` or ends `failed`.
- **No subscriptions or recurring payments.** Every payment is one-off.
- **No custody.** AneePay has no merchant balances: funds never touch our
  servers. There is nothing to "withdraw".
- **No fiat.** Only USDT, USDC, DAI on Polygon (production) and USDC on Amoy
  (sandbox).
- **No KYC.** Onboarding is a domain safety check for web accounts (see
  [Account setup](account-setup.md)); Telegram and offline accounts have no
  domain and skip it.

## Fees and settlement

- Flat **0.5%** per successful payment, calculated and deducted on-chain.
- Fee and net amount are visible after on-chain confirmation — in
  `GET /payments/{id}` and in reconciliation lists — not at creation time.
- The webhook payload includes `fee` and `net_amount` so you can reconcile
  without re-deriving anything.

## Networks and tokens

| | Production | Sandbox |
| --- | --- | --- |
| Network | Polygon mainnet (chain ID 137) | Amoy testnet (chain ID 80002) |
| Tokens | USDT, USDC, DAI | USDC |
| How | default | `?sandbox=yes` when creating the payment |

Details, contract addresses, and decimals: see
[Networks, tokens, and fees](../payments/networks-tokens-fees.md)
(or the [Reference](../reference/index.md) section).

## Next steps

- [Quickstart](quickstart.md) — accept your first payment.
- [Account setup](account-setup.md) — channel, wallet, callbacks, webhook
  secret (and the domain for web accounts).
- [Payment lifecycle](payment-lifecycle.md) — statuses, confirmations, finality.
