---
title: Protocol and wire
description: Review AneePay x402 wire v2 with the exact scheme on EVM networks, covering EIP-3009 authorizations, headers, sequence, and response mapping.
---

# Protocol and wire

AneePay speaks **x402 wire v2** with the **`exact`** scheme on **EVM** networks
only. Payment proof travels in three HTTP headers; the response body stays a
plain application response. This page describes what goes on the wire — the
SDK builds and parses all of it for you (see [SDK quickstart](quickstart-sdk.md)).

!!! note "Wire v2 only"

    Wire v1 is not supported. A version mismatch surfaces as the protocol error
    `invalid_x402_version`. Only HTTP transport is supported; the MCP layer is
    deferred (ADR 0001).

## Scheme `exact`

`exact` means the client must pay **exactly** the requested amount, in the
requested asset, to the requested recipient:

| Field               | Value                                                                                               |
| ------------------- | --------------------------------------------------------------------------------------------------- |
| `scheme`            | `exact`                                                                                             |
| `network`           | CAIP-2, EVM only — `eip155:<chainId>` (for example `eip155:137`)                                    |
| `amount`            | Exact amount in **atomic units**, as a **string** (for example `"10000"` = 0.01 USDC at 6 decimals) |
| `asset`             | ERC-20 token address (for example USDC on Polygon)                                                  |
| `payTo`             | The merchant's **gateway clone** address, not the merchant wallet                                   |
| `maxTimeoutSeconds` | Validity hint for the authorization                                                                 |
| `extra`             | `{name, version, assetTransferMethod: "eip3009"}`                                                   |

Amounts are compared **byte-for-byte as strings**: the server checks
`authorization.value` against the offered amount before any network call, so a
zero-padded value like `"010000"` is rejected.

## EIP-3009 authorization

The client pays by signing `transferWithAuthorization` (EIP-3009) over
EIP-712. The signed payload carries:

| Field                        | Meaning                                                                            |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| `from`                       | Payer address                                                                      |
| `to`                         | Must equal `payTo` (the gateway clone)                                             |
| `value`                      | Must equal the offered `amount`                                                    |
| `validAfter` / `validBefore` | Validity window; outside it → `..._authorization_valid_after` / `..._valid_before` |
| `nonce`                      | Single-use on-chain nonce — the core replay protection                             |
| `signature`                  | 65-byte ECDSA signature over the EIP-712 hash                                      |

The EIP-712 domain (`name`, `version`) is read **from the token contract
itself** (EIP-5267 `eip712Domain()`, with a `DOMAIN_SEPARATOR()` fallback), so
the `token.name` / `token.version` fields in the offer are security parameters,
not labels. For USDC on Polygon mainnet they are `("USD Coin", "2")`.

## Headers

All three headers carry base64-encoded compact JSON. Each carries a different
document; the response body is the resource server's own concern.

| Header              | Direction                                   | Payload                           |
| ------------------- | ------------------------------------------- | --------------------------------- |
| `PAYMENT-REQUIRED`  | Server → client (with `402`)                | The payment requirements document |
| `PAYMENT-SIGNATURE` | Client → server (with the retried request)  | The signed payment payload        |
| `PAYMENT-RESPONSE`  | Server → client (with the final `200`)      | The settlement result             |

Header names are case-insensitive. The constants are exported for building
your own headers and tests.

### `402` body (same as `PAYMENT-REQUIRED`)

```json
{
  "x402Version": 2,
  "resource": {
    "url": "https://api.example.com/report",
    "description": "Quarterly report",
    "mimeType": "application/json"
  },
  "accepts": [
    {
      "scheme": "exact",
      "network": "eip155:137",
      "amount": "10000",
      "asset": "0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359",
      "payTo": "0x1111111111111111111111111111111111111111",
      "maxTimeoutSeconds": 60,
      "extra": {
        "name": "USD Coin",
        "version": "2",
        "assetTransferMethod": "eip3009"
      }
    }
  ],
  "extensions": {}
}
```

`accepts` is an array for protocol compatibility, but only **`accepts[0]`** is
enforced — configure a single offer per route.

`error` is absent from a plain "you must pay" offer. It appears in both the
body and the header when the server rejects a payment, for example:

```json
{ "x402Version": 2, "error": "payment_invalid", "resource": { ... }, "accepts": [ ... ], "extensions": {} }
```

`extensions` is always `{}` unless you populate it.

### `PAYMENT-SIGNATURE` (decoded)

```json
{
  "x402Version": 2,
  "resource": { "url": "https://api.example.com/report" },
  "accepted": { "scheme": "exact", "network": "eip155:137", "amount": "10000", "...": "..." },
  "payload": {
    "signature": "0x…",
    "authorization": {
      "from": "0x…",
      "to": "0x…",
      "value": "10000",
      "validAfter": "0",
      "validBefore": "1767225600",
      "nonce": "0x…"
    }
  },
  "extensions": {}
}
```

`accepted` must match the offer; `payload` is the EIP-3009 authorization and
its signature. The server validates the pairing locally before calling
`/verify`.

### `PAYMENT-RESPONSE`

```json
{
  "success": true,
  "transaction": "0x…",
  "network": "eip155:137",
  "amount": "10000",
  "extensions": {}
}
```

!!! warning "`transaction` may be empty"

    A successful settlement does not guarantee a non-empty `transaction` field.
    Do not assume it is a transaction hash; if you need the hash, read it from
    your own payment records or webhooks
    ([Webhooks](../webhooks/overview.md)).

## Sequence

1. **Unpaid request.** Client `GET`s the paid route with no payment headers.
2. **Offer.** Server responds `402` with the requirements document in the body
   *and* base64-encoded in `PAYMENT-REQUIRED`.
3. **Signature.** Client signs the EIP-3009 authorization and retries the
   original request with `PAYMENT-SIGNATURE`.
4. **Verify.** Server decodes the header, validates locally (scheme, network,
   asset, `payTo`, amount, `authorization.to`/`value`), then calls the
   facilitator `POST /x402/verify`.
5. **Handler.** If verification passes, the protected handler runs.
6. **Settle.** Server calls `POST /x402/settle` with its Bearer API key. The
   facilitator re-verifies, then broadcasts against the gateway clone.
7. **Result.** Server responds `200` with `PAYMENT-RESPONSE`.

Two properties of this order matter:

- If the **handler fails** (status ≥ 400), the payment is **not settled** —
  no `PAYMENT-RESPONSE` is sent, and the client must retry with a fresh
  authorization. Make paid handlers idempotent ([Behavior](behavior.md)).
- If **settlement fails**, the server responds `402` and the paid body is
  discarded.

The FastAPI facade additionally reserves the authorization before verification:
a replayed header is rejected with `402 payment_already_used` without reaching
the facilitator.

## Response mapping

The two integration layers map failures differently on purpose.

| Situation                                  | FastAPI facade                              | `require_payment` middleware                    |
| ------------------------------------------ | ------------------------------------------- | ----------------------------------------------- |
| No or invalid `PAYMENT-SIGNATURE`          | `402` + `PAYMENT-REQUIRED`                   | `402` + `PAYMENT-REQUIRED`                      |
| Local validation failed                    | `402 error: payment_invalid`                 | `402` with the local error message              |
| `/verify` rejected                         | `402 error: payment_invalid` (reason logged) | `402` with the facilitator's reason code        |
| Authorization already presented            | `402 error: payment_already_used`            | Not detected — no replay store                  |
| Handler returned `>= 400`                  | Handler response, no settle                  | Handler response, no settle                     |
| `/settle` rejected                         | `402 error: settlement_failed`               | `402` with the facilitator's reason code        |
| Facilitator unreachable                    | `503` + `Retry-After`, RFC 7807 body         | `402` containing the `FacilitatorError` text    |
| Facade not started                         | `503`                                        | Not applicable                                  |

Both layers run the same local checks, in this order: scheme, network, asset,
`payTo`, exact `amount`, `authorization.to`, `authorization.value`. Everything
security-relevant beyond that — signature validity, payer identity, nonce
replay, validity window — is delegated to the facilitator and the chain.

## Related sections

- [SDK quickstart](quickstart-sdk.md) — build offers and protect routes.
- [FastAPI integration](fastapi.md) — the facade's error documents and hooks.
- [Facilitator API](facilitator-api.md) — what `/verify` and `/settle` do.
- [Security](security.md) — replay protection and signatures in depth.
