---
title: Glossary
description: Definitions of AneePay terms for payments, channels, accounts, webhooks, operation IDs, splits, batches, and x402 concepts used across the docs.
---

# Glossary

Terms used across the AneePay documentation.

| Term | Definition |
| --- | --- |
| **Account** | A merchant unit inside AneePay: channel (`web`, `telegram`, `offline`), optional domain (web only), receiving wallet, callback URLs, webhook secret. Identified by a UUID (`account_id`). |
| **API key** | Bearer credential for the API, format `ak_<8 hex>_<secret>`, created on the account's API keys page and shown once. Sent as `Authorization: Bearer ak_…`; AneePay stores only a prefix and an Argon2id hash. |
| **Scope** | Permission attached to an API key: `payments:read`, `payments:write`, or `reports:read` for current endpoints; `refunds:write`, `payouts:write`, and `subscriptions:write` are reserved. A known but missing scope is rejected with **403** `scope_denied`. |
| **`Origin` check** | Optional secondary check for **web** accounts: if the `Origin` header is present, it must match the account's domain, otherwise **403**. Telegram and offline accounts have no domain and skip it. |
| **`is_safe`** | Flag for **web** accounts saying the registered domain is not listed in malicious-domain databases (Google Safe Browsing). Payments are rejected with **403** while `false`; sandbox bypasses it. |
| **Magic link** | Passwordless login: a one-time link sent by email, valid 10 minutes. |
| **Hosted checkout** | AneePay-hosted payment page (`checkout_url`) with QR code and MetaMask deep link; handles network switching, balance checks, and either the contract call or the gasless USDC signature. |
| **`checkout_url`** | The hosted checkout URL returned by `POST /payments/`; redirect the customer there. Format: `https://aneepay.com/payment/{uuid}/`. A payment link is different: it is created with `POST /links` or the dashboard Payment Links page and opens at `/p/<slug>`. |
| **`success_url` / `fail_url`** | Pages on the **merchant's** site where the customer's browser is redirected after a successful / failed payment attempt. |
| **`status_url`** | Server endpoint on the **merchant's** site that receives the success webhook. |
| **`webhook_secret`** | Per-account secret used to compute and verify the `X-AneePay-Signature` HMAC. |
| **`X-AneePay-Signature`** | Webhook signature: HMAC-SHA256 hex digest of the raw request body keyed with `webhook_secret`. |
| **`operation_id`** | The payment UUID encoded as a `uint128` integer (`int(payment_id)`). Stored on-chain in `PaymentProcessed`, used in webhooks and for matching orders. Bijective with `payment_id`. |
| **`payment_id`** | The payment's UUID primary key. Recoverable from `operation_id` with `uuid.UUID(int=operation_id)`. Publicly readable (see [status and polling](../payments/status-and-polling.md)). |
| **Ledger entry** | Reconciliation row recorded atomically when a payment becomes `success`: `gross`, `fee`, `net`, `token`, `tx_hash`, `chain_id`, and `occurred_at`, linked to the payment. Exported by the reports endpoints and the dashboard ledger CSV (see [reconciliation](../payments/reconciliation.md#ledger-csv-columns)). |
| **`PaymentProcessed`** | Smart-contract event emitted by `PolygonStandardPayment` when funds are moved; one of the triggers for status confirmation. |
| **`PaymentReceived` / `RecipientPaid`** | Events emitted by `PolygonBatchPayment` for split and batch settlements: one `PaymentReceived` with totals and `payloadHash`, and one `RecipientPaid` per recipient. |
| **Confirmations / finality** | Number of blocks (default 12) AneePay waits after the on-chain event before marking a payment `success`. |
| **0.5% fee** | Flat platform fee (50 basis points), calculated and deducted on-chain inside the contract; the only platform fee. Gas is paid by the customer, except for standard USDC payments, which are gasless. |
| **Gasless payment** | Standard USDC payment on Polygon mainnet paid by an EIP-3009 signature: AneePay broadcasts the transfer and pays the gas. USDT, DAI, split and batch payments, payment links, and sandbox are never gasless ([details](../payments/gasless-payments.md)). |
| **Split payment** | Payment distributed to multiple recipient wallets by shares in basis points (sum = 10000, max 100 recipients). `POST /payments/split/` prepares an unsigned `PolygonBatchPayment.pay` transaction. |
| **Batch payment** | Payment distributed to multiple recipient wallets with explicit gross amounts (max 100 recipients). `POST /payments/batch/` prepares an unsigned `PolygonBatchPayment.pay` transaction. |
| **Prepared payment** | Split, batch, or linked payment record (`status: prepared`) with an unsigned transaction and preview returned by the API; it becomes `pending` after the customer broadcasts it. |
| **Payment link** | Reusable public `/p/<slug>` link with immutable payment parameters and an optional payment limit. `POST /links` creates one; `POST /links/{slug}/prepare` creates or reuses a prepared payment. |
| **`payouts`** | Optional webhook array (`[{address, amount}]`) with each recipient's net amount for a confirmed split or batch payment. |
| **Basis points (bps)** | Units of 0.01%: 50 bps = 0.5%, 10000 bps = 100%. Used for fees and split shares. |
| **Sandbox** | Test mode: `?sandbox=yes` forces Amoy (chain ID 80002), test USDC, `is_sandbox: true`, and bypasses `is_safe`. Works in production. |
| **Polygon / Amoy** | Production network (chain ID 137) and test network (chain ID 80002) used by AneePay. |
| **USDT / USDC / DAI** | ERC-20 stablecoins accepted on Polygon; sandbox uses test USDC on Amoy. |
| **Idempotency (webhooks)** | Safe duplicate handling: process each webhook once, keyed by `event_id`, regardless of retries. |
| **Reconciliation** | Matching your order records against AneePay's payment history with `GET /accounts/{account_id}/payments` or webhooks. |
| **ReDoc / `openapi.json`** | Auto-generated API reference at `https://api.aneepay.com/redoc` and its machine-readable schema. |
| **Gateway clone** | Per-merchant minimal proxy of the x402 gateway contract (EIP-1167/CREATE2); its `payTo` address receives x402 settlements, and the same clone is the `to` of a gasless USDC payment. |
| **Facilitator** | Server that verifies and settles x402 payments on behalf of a resource server (`/x402/verify`, `/x402/settle`). |
| **x402** | Payment protocol for machines/AI agents: HTTP `402` challenge with signed EIP-3009 authorizations. |
| **Non-custodial** | Funds move payer → contract → merchant wallet; AneePay never holds user assets. |
