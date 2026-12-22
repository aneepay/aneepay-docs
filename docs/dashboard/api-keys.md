---
title: API keys
description: Create, scope, restrict, rotate, and revoke AneePay API keys in the dashboard, and review IP allowlists and last-used timestamps.
---

# API keys

API keys authenticate your server's requests to the AneePay API. Every key
belongs to exactly one account and carries a fixed set of scopes, so a key can
never do more than you allow when you create it.

The API key is **not** the account UUID. The UUID identifies the account in
URLs and in webhooks; the key is the credential that authorizes the request.

## Create a key

1. Open the **Accounts** tab and expand the account.
2. Select **API Keys**, then fill in the create form:
    - **Label** — a name for the integration, for example `shop-backend` or
      `ci-pipeline`;
    - **Scopes** — only the permissions this integration needs (see
      [Scopes](#scopes));
    - **IP allowlist** — optional, one IP address or CIDR range per line.
3. Select **Create**.

!!! warning "Copy the key now"

    The full key is shown **once**, immediately after creation. Copy it into
    your secret manager before you leave the page. AneePay stores only an
    8-character prefix and an Argon2id hash, so the key cannot be recovered or
    displayed again.

The key looks like this:

```text
ak_1f3c9a20_8Yk2mQ...32-byte-secret
```

Send it in the `Authorization` header:

```bash
curl -X POST "https://api.aneepay.com/payments/" \
  -H "Authorization: Bearer ak_1f3c9a20_8Yk2mQ..." \
  -H "Content-Type: application/json" \
  -d '{"amount": "19.50", "token": "usdt", "network": "polygon"}'
```

## Scopes

Scopes are a closed set. A key with an empty or unknown scope is rejected, and
there is no super-scope that grants everything.

| Scope | Grants |
| --- | --- |
| `payments:read` | `GET /accounts/{account_id}/payments`, `GET /x402/merchant` |
| `payments:write` | `POST /payments/`, `POST /payments/split/`, `POST /x402/settle` |
| `refunds:write` | Reserved; no endpoint uses it yet |
| `payouts:write` | Reserved; no endpoint uses it yet |
| `subscriptions:write` | Reserved; no endpoint uses it yet |
| `reports:read` | `GET /accounts/{account_id}/reports/payments.csv`, `GET /accounts/{account_id}/reports/ledger.csv` |

New keys get `payments:read` and `payments:write` by default. Remove a scope if
the integration does not need it — the next request that requires the missing
scope fails with **403** `scope_denied`.

Public endpoints need no key: `GET /payments/{id}`, `GET /x402/supported`,
`POST /x402/verify`, and `GET /health`.

## IP allowlist

The optional allowlist pins a key to specific source addresses. Enter one IPv4
address, IPv6 address, or CIDR range per line. Leave the field empty to allow
any IP. A request from an address outside the list fails with **403**
`ip_not_allowed` before the key is used.

An allowlist is useful for a fixed production egress IP. Do not set one for an
integration that runs on dynamic addresses, such as a developer laptop or a
serverless platform with rotating egress.

## Revoke and rotate

The key list shows every key with its prefix, label, scopes, creation date, and
last use. **Revoke** disables a key immediately.

- Revocation is soft: the key stops authenticating, but its record and audit
  trail stay visible in the **Revoked keys** section.
- A revoked key cannot be restored. Create a new key instead.
- To rotate without downtime: create a second key with the same scopes, deploy
  it to your servers, confirm traffic works, then revoke the old key.

A missing, malformed, unknown, or revoked key returns **401** `invalid_api_key`.
The response does not reveal whether the prefix exists.

## Last used

**Last used** is updated when the key authenticates a request. AneePay throttles
this write to at most once every five minutes per key, so the value can lag by a
few minutes. Use it to find stale keys, not as an exact audit log.

## Related sections

- [Authentication](../api/authentication.md) — header format, error codes, and
  the full validation table.
- [Endpoints](../api/endpoints.md) — which scope every endpoint requires.
- [Accounts](accounts.md) — the account card and the rest of the account fields.
- [Security best practices](../security/best-practices.md) — storing and
  rotating credentials.
