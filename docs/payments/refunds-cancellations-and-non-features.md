---
title: Refunds, cancellations, and non-features
description: Understand what AneePay does not support, including refunds, customer cancellations, subscriptions, custody, fiat on-ramps, and POL payments.
---

# Refunds, cancellations, and non-features

AneePay is a minimal on-chain payment gateway. Knowing what it **does not**
do is as important as knowing what it does — several behaviors common in
card gateways are deliberately absent.

## No refunds — full or partial

!!! danger "AneePay cannot issue refunds"
    AneePay is non-custodial and never holds payment funds. A full or partial refund must be arranged directly with the recipient merchant, whose wallet received the payment.

There is **no refund API, UI, operation, or support action** — neither full nor partial. Once a payment is `success`, the smart contract has already transferred the funds on-chain to the merchant wallet (minus the 0.5% fee), and the on-chain transaction cannot be reversed.

### Why AneePay cannot refund

- **No custody.** Funds move directly from the customer's wallet to the merchant wallet in one atomic on-chain transaction. AneePay never holds a balance and has no pool from which to return money.
- **No access to the recipient's wallet.** AneePay does not hold the private keys or signing authority for the merchant wallet, and cannot move, debit, or freeze funds in it. The platform also cannot deduct a refund from future payments because no merchant balance exists.
- **No reversal path.** The payment contracts have no refund or reversal function, and the platform has no administrative operation that can undo a settled payment or return the on-chain fee.

If a customer asks AneePay for a refund, direct them to the merchant or recipient they paid. Only that party can decide whether to return funds and send them from their own wallet. AneePay cannot approve, process, force, or forward a refund request.

### Full and partial refunds

A full or partial refund is a **wallet-to-wallet transfer made by the merchant outside AneePay**:

- **Full refund:** the merchant sends the agreed full amount back to the customer's wallet from their own wallet.
- **Partial refund:** the merchant sends back an agreed partial amount from their own wallet.

Only the recipient merchant can initiate the transfer; AneePay cannot initiate, reverse, or confirm it. The 0.5% fee already settled on-chain is not returned by AneePay. AneePay does not record or report either type of refund, so track them in your own order system and credit the customer according to your own policy.

## No customer cancellation

A customer **cannot cancel** a payment:

- There is no cancel endpoint.
- The hosted checkout has no cancel button — the customer can close
  the tab, which leaves the payment `pending`.
- No webhook or status change is ever triggered by a customer abandoning a
  payment.

**What this means for you:** a `pending` payment may sit forever. Set your
own expiry policy — for example, treat payments still `pending` after N minutes
as abandoned, and never reserve stock until the payment is `success`.

## No subscriptions or recurring payments

Every payment is a **one-off checkout**: a fixed amount, a fixed token, a
fixed recipient. There is no scheduling, no interval, no stored mandate, no
recurring billing, and no tokenized card-like credentials. To run a
subscription, create a new payment for each billing period from your backend
and track the schedule yourself.

## No custody, no withdrawal

Funds go **directly from the customer's wallet to the merchant wallet** in a
single atomic transaction. AneePay never holds balances on behalf of
merchants and provides no withdrawal or payout endpoint. This is the meaning
of "non-custodial" here.

## No fiat on-ramp

Customers pay in USDT, USDC, or DAI on Polygon. There are no card payments,
bank transfers, or automatic conversion for the customer (see
[Networks, tokens, and fees](networks-tokens-fees.md)).

## No native-token payments

The payment contracts accept **ERC-20 tokens only**. Sending POL (the native
token) to the contract address reverts.

## Summary table

| Feature | Status |
| --- | --- |
| Refunds (full or partial) | Not available from AneePay; the recipient merchant handles them from their own wallet |
| Customer cancel | Not supported; abandoned checkouts stay `pending` |
| Subscriptions / recurring | Not supported |
| Custody / withdrawal | Not supported (non-custodial) |
| Fiat payments | Not supported |
| Native token (POL) payments | Rejected by the contract |
| Partial captures / auth-then-capture | Not supported (single atomic payment) |

## Related sections

- [Payment lifecycle](../getting-started/payment-lifecycle.md) — how `pending` resolves and why `success` is final.
- [Security model](../security/security-model.md) — the non-custodial fund flow and trust boundaries.
- [Geo-blocking](geoblocking.md) — how to restrict customers by country or region on your side.
- [FAQ](../faq.md) — refund, integration, and customer questions.
