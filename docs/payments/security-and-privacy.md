---
title: Security and privacy
description: Protect API keys, avoid personal data in public payment descriptions, understand public payment reads, and review privacy controls for integrations.
---

# Security and privacy

AneePay's public-read design and server-to-server API create a few privacy
rules you must follow when integrating.

## Your API key is a server-side secret

The API key (`ak_<prefix>_<secret>`, sent as `Authorization: Bearer ...`) is the
credential that authorizes a request; the account is derived from it. The
account UUID is **not** a credential; it only identifies the account in URLs and
webhooks. Never put the key in browser code, mobile apps, templates, or
client-side requests: anyone who holds it can create payments on your account.
Create payments from your backend only.

The full key is shown **once**, at creation. AneePay stores only the 8-character
prefix and an Argon2id hash, so a lost key cannot be recovered. Rotate by
creating a second key with the same scopes, deploying it, and then revoking the
old one. Revocation is soft, and a revoked key cannot be restored.

## `description` is public — no personal data

The payment `description` is:

- displayed to the customer on the hosted checkout page;
- returned by the **public** `GET /payments/{id}` (no API key required);
- stored in the payment record.

A payment's `id` is **not a secret**: it is derivable from the on-chain
`operation_id` (`uuid.UUID(int=operation_id)`), so anyone who watches the
chain for a payment can reconstruct the UUID and read the payment.

Therefore:

- **Do** put an order number, invoice ID, or short label.
- **Do not** put customer names, emails, phone numbers, addresses, or any
  other PII in `description`.

The API accepts up to 500 characters, but brevity is also privacy.

## `GET /payments/{id}` is public by design

This is intentional: requiring a key would give a false sense of secrecy, since
the payment UUID is already recoverable from the public chain. What it means in
practice:

- Anyone who learns a payment UUID can read that payment's status, amount,
  token, network, and `description` — another reason the `description` must
  stay free of PII.
- Payment `id`s are safe to show to the **owning** customer (for example, on an
  order confirmation page) but do not print them on public marketing materials.

Fields that do **not** appear in the public response: your `account_id`, your
wallet beyond what is needed to complete the payment, webhook secrets, and
recipient account balances.

## Where an API key is required

A key is required exactly where the server must know **which merchant** is
acting. The account comes from the key, so the account UUID is never sent as a
credential:

- `POST /payments/`, `POST /payments/split/`, `POST /payments/batch/` —
  creating or preparing payments, scope `payments:write`;
- `POST /links`, `GET /links`, `POST /links/{slug}/close` — managing payment
  links, scopes `payments:write` and `payments:read`;
- `GET /accounts/{account_id}/payments` — reading an account's history, scope
  `payments:read`; the key must belong to `account_id` in the path, otherwise
  `403 account_id_mismatch`;
- `GET /x402/merchant`, `POST /x402/settle` — x402 facilitator calls, scope
  `payments:read` and `payments:write` respectively.

It is **not** required on `GET /payments/{id}`, `GET /links/{slug}`, or
`POST /links/{slug}/prepare` — the payment UUID or link slug is the capability
— see above.

A rejected key is deliberately uniform: a missing, malformed, unknown, or
revoked key all return `401 invalid_api_key`, so the API does not reveal whether
a key prefix exists. A valid key used from the wrong IP, or without the scope an
endpoint needs, fails with `403 ip_not_allowed` or `403 scope_denied`.

## Split and batch recipients are public

For split, batch, and linked payments, the recipient list, shares or gross
amounts, and net payouts are stored in `payment_details` and returned by the
public status endpoint; the hosted dApp and webhook also show them. Treat the
recipient structure as public: use wallet addresses only, never labels
containing personal information. A payment link slug is a public capability
token; share the link only with the intended customer, and close it when it
should stop accepting payments.

## Webhook secrets

Each account has a `webhook_secret`. It is generated when the account is
created and stays visible on the account card in the dashboard for as long as
you need it. Use it only to verify `X-AneePay-Signature` (HMAC-SHA256 of the raw
body) on incoming webhooks — never in any client-facing context. Details:
[Payload and signature](../webhooks/payload-and-signature.md).

## Origin check and `is_safe` (web channel)

Two independent protections on payment creation, both applying only to
accounts on the **web** channel. Telegram and offline accounts have no domain,
so neither check runs for them.

- **`Origin` (optional):** if the browser-style `Origin` header is present it
  must match the account's registered `domain`, otherwise the request is
  rejected with 403. Server-to-server calls usually omit `Origin`, so this is
  a secondary check, not the primary one.
- **`is_safe` (enforced server-side):** web accounts whose domain is flagged by
  Google Safe Browsing (or related feeds) get `is_safe: false`, and payments
  from them are rejected with 403 until the flag clears. Sandbox
  (`?sandbox=yes`) bypasses this check.

## Network surface

- The API is server-to-server, not a browser API; cross-origin browser requests
  are not supported.
- Rate limiting is applied before requests reach the API. If you exceed it you
  receive `429` — retry with backoff.

## Checklist

- [ ] The API key lives only in server-side configuration or a secret manager.
- [ ] Each key carries only the scopes its integration needs.
- [ ] Leaked keys are revoked and replaced with a new key, never reused.
- [ ] `webhook_secret` is stored in a secrets manager, never in the repo.
- [ ] `description` contains an order reference — no PII.
- [ ] Payment UUIDs are only shown to the customer who owns the order.
- [ ] Webhook signature verification is enabled (reject on mismatch).
- [ ] `is_safe: false` responses are alerted on (domain reputation problem).

## Related

- [Create a payment](create-payment.md) — authentication headers.
- [API keys](../dashboard/api-keys.md) — scopes, allowlists, and revocation.
- [Idempotency and retries](idempotency-and-retries.md).
