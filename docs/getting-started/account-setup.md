---
title: Account setup
description: Create an AneePay account, configure the origin check, webhook secret, receiving wallet, and API keys, and complete the setup security checklist.
---

# Account setup

An AneePay account is the unit of identity for the API: it owns a channel and,
for the web channel, a domain; a receiving wallet, callback URLs, a webhook
secret, and one or more API keys. This page describes every field and the rules
around it.

## Logging in

The dashboard uses **passwordless login**:

1. Enter your email on [aneepay.com](https://aneepay.com).
2. You get a magic link by email, **valid for 10 minutes**.
3. Follow the link — you land in the dashboard with an active session
   (sessions last up to 2 weeks).

An expired or invalid link shows an error page — request a new one.

## Account fields

| Field | Purpose |
| --- | --- |
| `id` | Account UUID. Identifies the account in URLs, the dashboard, and webhooks. API calls are authenticated with an [API key](../dashboard/api-keys.md), not with this value. |
| `channel` | Where the merchant came from: `web`, `telegram`, or `offline`. Chosen at creation; the default is `web`. |
| `domain` | **Web channel only.** Registered site domain; checked against the `Origin` header and against malicious-domain databases. Unique among web accounts. Telegram and offline accounts have no domain. |
| `wallet` | EVM address (42 characters, `0x…`) that receives the net payment amount. |
| `success_url` | Page on **your** site where the customer lands after a successful payment. |
| `fail_url` | Page on **your** site for failed payments, with a retry option. |
| `status_url` | Server endpoint on **your** site that receives the success webhook. Required for `web` and `telegram`; `offline` may leave it empty (no webhooks are sent). |
| `webhook_secret` | Secret used to verify `X-AneePay-Signature`. Auto-generated; displayed on the account card, not rotatable. |
| `is_safe` | **Web channel only.** Domain safety flag. Payments from a web account are rejected with **403** when `false`. |

### Channels

| Channel | `domain` | `Origin` check | Safe Browsing / `is_safe` | `status_url` |
| --- | --- | --- | --- | --- |
| `web` | Required, unique | Yes | Yes | Required |
| `telegram` | Not stored | Skipped | Skipped | Required |
| `offline` | Not stored | Skipped | Skipped | Optional — empty means no webhooks |

The payment contract is the same for every channel: `POST /payments/` returns a
`checkout_url`, and the customer pays on the hosted page. For `telegram` and
`offline` no domain exists, so AneePay identifies the merchant by the API key
alone.

!!! warning "`success_url`, `fail_url`, and `status_url` are your pages"
    These are ordinary resources on the **merchant's site**, not AneePay pages:

    - `success_url` / `fail_url` — storefront pages ("Order paid" /
      "Payment incomplete" with a retry button).
    - `status_url` — a server endpoint that verifies the signature and
      finalizes the order.

## `Origin` check (`web` channel)

- `domain` is what the customer-facing site is registered as; it must be
  unique among web accounts.
- If a **web** account request carries an `Origin` header, it must match the
  account's domain. A mismatch is rejected with **403** `domain_mismatch`. The
  account is derived from the API key; `Origin` is only a secondary check.
- Telegram and offline accounts have no domain, so the `Origin` check does not
  apply to them.

## Domain safety (`is_safe`, `web` channel)

`is_safe` indicates that the registered domain is not listed in known
malicious-domain databases (Google Safe Browsing and related feeds). The
domain is re-checked when you sign in — for every account not checked in the
last 7 days — and the flag is updated after each check.

- Payments from **web** accounts with `is_safe: false` are rejected with
  **403** `account_not_safe`.
- New web accounts start as `is_safe: false` until the first check passes.
- Telegram and offline accounts have no domain; the safety check does not
  apply to them and does not block their payments.
- Sandbox mode (`?sandbox=yes`) temporarily bypasses the check.

If you believe your domain was flagged by mistake, contact support.

## Webhook secret

- Generated automatically at account creation (random 32-character string).
- Displayed on the account card every time you open it in the
  [dashboard](../dashboard/accounts.md#the-account-card) — there is **no
  rotation control** anywhere, so treat both the card and the secret as
  sensitive.
- Never log it, never put it in frontend code or public repositories.
- It signs every webhook: `X-AneePay-Signature` is an HMAC-SHA256 hex digest
  of the raw request body keyed with this secret.
  See [Payload and signature](../webhooks/payload-and-signature.md).

## Receiving wallet

- Any EVM address controlled by you (42 characters, checksum optional).
- This is where the contract sends the net amount after deducting the 0.5%
  fee — AneePay has no withdrawal step because funds never sit with us.
- For split and batch payments, include the account wallet in the recipient
  list when the merchant should receive part of the payment.

## API keys

Every API request is authenticated with a bearer API key that belongs to one
account. Create keys on the account's **API keys** page in the dashboard — see
[API keys](../dashboard/api-keys.md) for the full workflow.

- The full key is shown **once**, at creation. AneePay stores only an 8-character
  prefix and an Argon2id hash, so it cannot recover a lost key.
- A key grants only the scopes selected at creation. The default is
  `payments:read` and `payments:write`; grant more only when an integration
  needs it.
- An optional IP allowlist restricts a key to specific IP addresses or CIDR
  ranges.
- Revoke a key from the same page. Revocation is soft: the key stops working,
  but its record stays for audit.

To rotate a key, create a new key, deploy it, then revoke the old one. Both keys
stay valid during the switch, so there is no downtime.

!!! warning "A leaked key is a payment credential"
    A key with `payments:write` can create payments on your account, and a key
    with `payments:read` can read your payment history. Revoke a leaked key
    immediately. Other account settings — `success_url`, `fail_url`,
    `status_url`, `wallet` — are changed only from the authenticated dashboard,
    and `webhook_secret` cannot be changed at all.

## Security checklist

- [ ] Payment creation calls come from your server only.
- [ ] API keys are stored in server-side configuration or a secret manager, one
  key per integration and environment.
- [ ] Keys grant only the scopes the integration needs.
- [ ] `webhook_secret` is stored securely and never logged.
- [ ] Every webhook is signature-verified before any order state changes.
- [ ] Orders are matched strictly by `operation_id`.
- [ ] `description` contains no personal or sensitive data (it is public).

## Next steps

- [Quickstart](quickstart.md) — create the first payment.
- [Account payments and export](../payments/reconciliation.md) — reconcile
  with `GET /accounts/{account_id}/payments`.
