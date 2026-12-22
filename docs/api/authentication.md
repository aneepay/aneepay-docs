---
title: Authentication
description: Authenticate AneePay API requests with Bearer API keys, understand scopes, key validation and lifecycle, origin checks, sandbox mode, and request IDs.
---

# Authentication

Every call that acts on an account is authenticated with a **Bearer API key**.
You create keys per account in the [dashboard](../dashboard/api-keys.md); the
account is derived from the key, so there is no account id to send separately.

```http
Authorization: Bearer ak_1a2b3c4d_<secret>
```

A key has three parts: the `ak_` prefix, an 8-character hex **prefix** that
identifies the key in our database, and a random **secret**. We store only the
prefix and an Argon2id hash of the full key — the full value is shown **once**,
at creation time, and cannot be recovered afterwards.

!!! warning "Server-side only"

    An API key is a secret. Never send it from a browser, embed it in a page, or
    put it in a mobile app — anything client-side leaks it. All authenticated
    calls must be proxied through your server. Store keys in a secret manager,
    not in source control.

## Which endpoints need a key

| Endpoint | Required scope |
| --- | --- |
| `POST /payments/` | `payments:write` |
| `POST /payments/split/` | `payments:write` |
| `GET /accounts/{account_id}/payments` | `payments:read` — and the key's account must equal `account_id` in the path, otherwise `403 account_id_mismatch` |
| `GET /accounts/{account_id}/reports/payments.csv` | `reports:read` — and the key's account must equal `account_id` in the path, otherwise `403 account_id_mismatch` |
| `GET /accounts/{account_id}/reports/ledger.csv` | `reports:read` — and the key's account must equal `account_id` in the path, otherwise `403 account_id_mismatch` |
| `GET /x402/merchant` | `payments:read` |
| `POST /x402/settle` | `payments:write` |
| `GET /payments/{payment_id}` | Public — the payment UUID is the capability |
| `GET /x402/supported` | Public |
| `POST /x402/verify` | Public |
| `GET /health` | Public |

Requests without a key, or with a key that lacks the required scope, are
rejected before any business logic runs.

!!! note "Treat read URLs as secrets too"

    `GET /payments/{payment_id}` addresses the payment by UUID alone, so anyone
    who knows a payment UUID can read that payment. Keep payment URLs
    server-side, out of logs and referrers, like the API key itself. Listing an
    account's payments still requires a key with `payments:read`, so a payment
    UUID on its own does not expose the list.

## Scopes

Scopes are a closed list. A key with an empty scope list, or with a scope we do
not recognise, is treated as invalid — there is no super-scope and no implicit
wildcard.

| Scope | Grants |
| --- | --- |
| `payments:read` | `GET /accounts/{account_id}/payments`, `GET /x402/merchant` |
| `payments:write` | `POST /payments/`, `POST /payments/split/`, `POST /x402/settle` |
| `reports:read` | `GET /accounts/{account_id}/reports/payments.csv`, `GET /accounts/{account_id}/reports/ledger.csv` |
| `refunds:write`, `payouts:write`, `subscriptions:write` | Reserved for future endpoints; a key carrying them behaves exactly as its other scopes allow |

New keys get `payments:read` and `payments:write` by default. Grant only what an
integration needs: a reporting job does not need `payments:write`.

## Key validation

| Situation | Response |
| --- | --- |
| Header absent | `401 invalid_api_key` |
| Header is not `Bearer ak_...` | `401 invalid_api_key` |
| Unknown, malformed, or revoked key | `401 invalid_api_key` |
| Client IP outside the key's allowlist | `403 ip_not_allowed` |
| Key lacks the required scope | `403 scope_denied` |
| Key's account differs from the path `account_id` | `403 account_id_mismatch` |
| Account flagged `is_safe: false` (web channel only) | `403 account_not_safe` (payment and settle creation only) |

```json title="401 — missing or invalid key"
{
  "type": "about:blank",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Invalid or missing API key",
  "instance": "/payments/",
  "code": "invalid_api_key",
  "request_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479"
}
```

Every rejection returns the same `401 invalid_api_key` — we do not reveal
whether a prefix exists, whether the secret was wrong, or whether the key was
revoked. Fix the credential; retrying the same request will not help.

### IP allowlist

A key can optionally restrict the source IPs that may use it. The allowlist
accepts one IPv4 or IPv6 address or CIDR block per line. When the list is empty,
any IP may use the key. A request from outside the list fails with
`403 ip_not_allowed` even if the key itself is valid.

## Key lifecycle

- **Create** a key on the account page: give it a label (for example
  `ci-pipeline`), choose scopes, optionally add IPs. The full key is shown once.
- **Rotate** by creating a second key and switching your integration, then
  revoking the first. More than one key can be active at a time, so rotation does
  not need downtime.
- **Revoke** a key when it is no longer needed or may have leaked. Revocation is
  soft: the key stops working immediately but stays in the list for audit, and
  it cannot be restored.
- **Audit** the *Last used* column to spot keys nobody uses and revoke them.

## `Origin` — a secondary check (web channel)

On the payment creation endpoints (`POST /payments/` and
`POST /payments/split/`), for accounts on the **web** channel only: if a
request carries an `Origin` header, its host (port stripped) must equal the
`domain` registered on the account; otherwise the request fails with
`403 domain_mismatch`. Telegram and offline accounts have no domain, so the
check is skipped for them. Other endpoints do not check `Origin`.

Your server normally does not send `Origin` at all — browser requests do, which
is one more reason never to call the API from a browser. The check exists for
integrations that forward it deliberately.

## `is_safe` and sandbox mode (web channel)

Only **web** accounts carry a domain-reputation flag:

- `is_safe: true` — the domain passed Google Safe Browsing checks.
- `is_safe: false` — standard, split, and batch payment creation fail with
  `403 account_not_safe`, preparing a payment from a link fails with the same
  error, and `POST /x402/settle` also rejects the request. Creating or listing
  a link itself does not run the domain safety check.
  `GET /x402/merchant` only checks that the account exists. The dashboard shows
  the remediation steps on the account card
  ([Accounts](../dashboard/accounts.md)).
- Telegram and offline accounts have no domain; `is_safe` does not apply to
  them and never blocks their payments.

`POST /payments/?sandbox=yes` bypasses the `is_safe` check and forces test
values (network `amoy`, token `usdc`, `is_sandbox: true` in the payload) —
see [Sandbox](../sandbox.md). The same applies to
`POST /payments/split/?sandbox=yes` and `POST /payments/batch/?sandbox=yes`:
sandbox split and batch payments use test USDC and the Amoy
`PolygonBatchPayment` contract. `422 split_sandbox_unsupported` or
`batch_sandbox_unsupported` appears only on a deployment where that Amoy
contract is not configured. Payment link creation uses the explicit
`network: "amoy"` and `token: "usdc"` fields instead of `?sandbox=yes`; links
do not accept other tokens on Amoy.

## Correlation: `X-Request-ID`

You may send an `X-Request-ID` header on any request. Error responses carry its
value in the `request_id` field; if you do not send one, the server generates a
UUID. Include `request_id` when contacting support — see
[Errors](errors.md).

## Related sections

- [API keys](../dashboard/api-keys.md) — create, scope, and revoke keys.
- [Overview](overview.md) — base URL and conventions.
- [Endpoints](endpoints.md) — endpoint map with per-endpoint auth.
- [Errors](errors.md) — error envelope and codes.
- [Security and privacy](../payments/security-and-privacy.md) — key handling rules.
