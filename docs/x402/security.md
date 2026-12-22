---
title: Security
description: Review x402 SDK beta security properties, including replay protection, signatures, account boundaries, threat model, and configuration hygiene.
---

# Security

The x402 SDK **`aneepay-x402`** is in **beta** (0.3.0): the money path is
guarded and covered by the test matrix in [Testing](testing.md), but the API and
error messages may still change before 1.0, and the known gaps are published in
[Behavior and caveats](behavior.md). This page explains the security model
behind that status.

!!! note "Scope"

    This is the merchant-facing threat model for HTTP x402 on EVM networks.
    Contract-level details are in [Gateway contracts](gateway-contracts.md);
    account-level controls are in the [API reference](../api/overview.md).

## Non-custodial by construction

| Participant   | What it can do                                                | What it cannot do                                                    |
| ------------- | ----------------                                              | --------------------                                                 |
| Payer         | Sign an authorization for exactly `amount` to exactly `payTo` | Pay a different recipient or amount — the signature would not verify |
| Gateway clone | Split the transfer: fee → feeRecipient, net → merchant        | Send funds anywhere else — `merchant` is fixed at initialization     |
| Facilitator   | Submit settlements on your behalf                             | Redirect funds — the settlement call takes no recipient argument     |
| Your server   | Hold the account API key, trigger verify/settle               | Hold any private key                                                 |
| SDK           | Build offers, validate headers, call the facilitator          | Hold a wallet key or persist state                                    |

No merchant wallet key exists in the system to steal: the payout destination is
`authorization.to`, which the payer signs to your deterministic clone address.

## Replay protection

| Layer              | Mechanism                                                                                                                                                                                   |
| -------            | -----------                                                                                                                                                                                 |
| On-chain           | EIP-3009 `nonce` is single-use — a replayed `transferWithAuthorization` reverts at the token                                                                                                |
| Validity window    | `validAfter` / `validBefore` bound the authorization in time                                                                                                                                |
| Facilitator        | Checks nonce state and authorization validity during `/verify` and again at `/settle`                                                                                                       |
| Settlement records | The `payment_id` is derived deterministically from `network`, `payer`, and `nonce`, so concurrent or repeated settles of one authorization resolve to the same record and cannot double-pay |
| SDK facade         | Reserves a `payment_id` in a `ReplayStore` before `/verify` (TTL = `maxTimeoutSeconds + 60`), so a replayed header is rejected with `402 payment_already_used` before any facilitator call. Process-local by default; fail-closed |
| SDK middleware     | Stateless: validates structure and exact-match fields locally and leaves nonce/balance truth to the facilitator and the chain              |

!!! warning "The SDK does not track spent nonces"

    The chain is the authority, and a reservation is not a substitute for it.
    The facade's default `MemoryReplayStore` only sees one process — a
    multi-worker deployment needs a shared store, or replay attempts will be
    caught by the facilitator and the chain instead. Good enough as a second
    layer, never as the only one. Also make your paid handler idempotent on
    the `PAYMENT-RESPONSE` transaction.

## Signatures

- The client signs EIP-712 `transferWithAuthorization`; the facilitator
  recovers the signer and compares it with `from`, the `payTo` recipient, and
  the exact `value`.
- The EIP-712 domain is read **from the token contract** (EIP-5267 with a
  `DOMAIN_SEPARATOR()` fallback), so a wrong `token.name`/`token.version` in
  your config makes signatures fail to verify — they are security parameters,
  not labels (USDC on Polygon mainnet: `("USD Coin", "2")`).
- Signature, amount, and recipient checks happen **twice**: local checks in the
  SDK before any network call, then read-only `/verify`, then a re-verify
  inside `/settle`.
- Malformed headers never reach the facilitator: they are rejected locally.
  The facade answers with a generic `payment_invalid`; the middleware echoes
  the decoder's client-safe message. Neither returns a traceback.

## Account boundary

The API key determines which account a settlement belongs to and therefore which
`merchant` wallet receives funds. A key used for settlement needs
`payments:write`; a key with only `payments:read` can read the merchant document
and cannot move money.

- Sent by **your server only**, never from a browser or an agent, and never
  logged.
- Missing, malformed, unknown, or revoked key → `401` `invalid_api_key`; IP
  outside the key's allowlist → `403` `ip_not_allowed`; missing scope → `403`
  `scope_denied`; unsafe account → `403` `account_not_safe`
  ([Facilitator API](facilitator-api.md#authentication)).
- Scope a key to the job it does. Split read and write traffic across two keys
  when an integration only needs one, so a leaked reporting key cannot settle.
- Keep the key rotation-ready: create a second key, deploy it, then revoke the
  old one ([API keys](../dashboard/api-keys.md)).

## Threat model

| Threat                                 | Mitigation                                                                                                                                   |
| --------                               | ------------                                                                                                                                 |
| Replayed payment proof                 | On-chain single-use nonce + validity window + deterministic settlement id                                                                    |
| Payer pays the wrong merchant          | `authorization.to` must equal your clone `payTo`, checked locally and on-chain                                                               |
| Attacker front-runs your clone address | The factory deploys and initializes a clone in one atomic step — nobody can deploy a clone at your address with their own `merchant`         |
| Facilitator redirects funds            | Impossible: no recipient argument, `merchant` fixed at initialization                                                                        |
| Compromised settlement key             | The service can submit settlements only to merchants already bound to their clone, and never holds or redirects merchant funds               |
| Tampered offer (amount/asset swapped)  | Amount compared byte-for-byte; asset and network checked against your config before `/verify`                                                |
| Leaked API key                        | Scope-limited, per-key IP allowlist, soft revoke from the dashboard; a read-only key cannot settle. Rotate through [API keys](../dashboard/api-keys.md) |
| Error text leaking infrastructure      | The facade returns a sanitized problem document; the middleware echoes `FacilitatorError` text, which can reveal service URLs — scrub it if your client surface is public |
| Unencrypted transport                  | Run the resource server and all facilitator calls over TLS                                                                                   |

## Configuration hygiene

- `PaymentConfig` holds exactly one secret: `api_key`. Read it from the
  environment or a secret manager, never from source control, and keep it out of
  your own request logs and error reports. The SDK does not log it.
- Build offers **once at startup**; an immutable snapshot cannot drift from
  what was verified.
- `extra="forbid"` on config and wire schemas is intentional: an unknown
  field from a newer facilitator raises `ValidationError` instead of being
  silently ignored — treat it as a version-skew signal and upgrade the SDK.
- Pass a shared `httpx.AsyncClient` in production so facilitator calls reuse
  TLS connections rather than opening one per request. The facade deliberately
  creates **one** long-lived client at startup; `require_payment` accepts
  `client=` for the same effect — without it, a fresh client is created per
  request.

## Reporting

Security issues in the SDK or the x402 endpoints follow the same channel as
the rest of the platform — see [Troubleshooting](troubleshooting.md) for
support routes. Please include the SDK version (`aneepay-x402`) and whether
the issue affects verify, settle, or local validation.

## Related sections

- [Protocol and wire](protocol-and-wire.md) — what is signed and sent.
- [FastAPI integration](fastapi.md) — replay guard and sanitized error documents.
- [Behavior and caveats](behavior.md) — the security-relevant limitations.
- [Gateway contracts](gateway-contracts.md) — the on-chain settlement model.
- [Testing](testing.md) — proving the checks hold in your own suite.
