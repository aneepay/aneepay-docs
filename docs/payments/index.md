---
title: Payments
description: Understand AneePay payment types, hosted checkout, status tracking, reconciliation, limits, fees, and links to detailed integration guides.
---

# Payments

Payments are created through the API and confirmed on-chain by the customer's
wallet. This section covers every payment type, the hosted checkout, fees and
rounding, status tracking, and the limits and non-features you need to know
before integrating.

## Payment types and checkout

- [Create a payment](create-payment.md) — `POST /payments/`, request fields,
  response, and errors.
- [Hosted checkout and dApp](checkout-and-dapp.md) — what the customer sees at
  `checkout_url` and how the wallet pays.
- [Gasless payments](gasless-payments.md) — one-signature USDC payments where
  AneePay pays the gas.
- [Split and batch payments](split-payments.md) — distribute one payment across
  up to 100 recipients.
- [Payment links](payment-links.md) — reusable `/p/<slug>` checkout URLs.

## Status, reconciliation, and limits

- [Status and polling](status-and-polling.md) — `GET /payments/{id}` and the
  public status endpoint.
- [Reconciliation](reconciliation.md) — payment lists, CSV reports, and ledger
  exports.
- [Networks, tokens, and fees](networks-tokens-fees.md) — Polygon, Amoy,
  supported tokens, contracts, and the 0.5% fee.
- [Amounts, rounding, and limits](amounts-rounding-and-limits.md) — API,
  storage, and on-chain precision rules.
- [Idempotency and retries](idempotency-and-retries.md) — what is and is not
  idempotent, and how to retry safely.
- [Geo-blocking](geoblocking.md) — why AneePay does not restrict regions and
  how to enforce rules yourself.
- [Security and privacy](security-and-privacy.md) — secrets, public fields, and
  `description` hygiene.
- [Refunds and non-features](refunds-cancellations-and-non-features.md) — no
  refunds, cancellations, subscriptions, or custody.

## Related sections

- [Webhooks](../webhooks/index.md) — the primary payment status channel.
- [API](../api/index.md) — endpoint reference and authentication.
- [Smart contracts](../developers/contracts/index.md) — on-chain payment
  contracts.
