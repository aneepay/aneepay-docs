---
title: Troubleshooting
description: Resolve x402 verify and settle errors, settlement_pending states, wrong network or amount issues, unreachable facilitator errors, and facade 503s.
---

# Troubleshooting

Start with the symptom, then check the error code the facilitator returned.
Protocol failures arrive as `200` with `success`/`isValid` false plus a code;
transport problems arrive as HTTP `4xx`. The SDK turns both — plus its own
local rejections — into the client-facing `402` error string. The FastAPI
facade additionally answers some conditions with `503` so a misconfigured
deployment cannot serve for free (see [Facade returns 503](#facade-returns-503)).

## Verify and settle errors

| Symptom                                                          | Likely cause                                                                  | Fix                                                                                                                            |
| ---------                                                        | --------------                                                                | -----                                                                                                                          |
| `invalid_exact_evm_payload_signature`                            | Wrong `token.name`/`version` for the token, wrong signer, corrupted signature | Confirm the EIP-712 domain matches the token — USDC on Polygon mainnet is `("USD Coin", "2")`; rebuild the config              |
| `invalid_exact_evm_payload_recipient_mismatch`                   | `authorization.to` ≠ `payTo`                                                  | Use the clone address from `GET /x402/merchant`, not your wallet                                                               |
| `invalid_exact_evm_payload_authorization_value_mismatch`         | Signed `value` ≠ offered amount                                               | Amounts are string-exact — build both with `build_amount` from the same source; no floats, no padding (`"010000"` ≠ `"10000"`) |
| `..._valid_after` / `..._valid_before`                           | Authorization outside its validity window                                     | Client must sign fresh; check clock skew and `max_timeout_seconds`                                                             |
| `invalid_network`                                                | Network not supported or not serviceable                                      | Offer `eip155:137` in production; Amoy has no factory and is not serviceable                                                   |
| `invalid_scheme` / `unsupported_scheme` / `invalid_x402_version` | Not wire v2 `exact`                                                           | Use `aneepay-x402` — it only speaks v2/`exact`                                                                                 |
| `insufficient_funds`                                             | Payer balance < amount                                                | Fund the payer wallet                                                                                                          |
| `invalid_transaction_state`                                      | Authorization already used                                                    | Nonces are single-use — sign a new authorization                                                                               |
| `unexpected_verify_error` / `unexpected_settle_error`            | Facilitator-side fault                                                        | Retry with a fresh authorization; if persistent, contact support with the `request_id`                                         |
| `invalid_payment` / `settlement_failed`                          | Facilitator returned no code; the SDK substituted one                         | Inspect server logs for the underlying `FacilitatorError`                                                                      |
| HTTP `401 invalid_api_key`                                       | Key missing, malformed, unknown, or revoked                                   | Send `Authorization: Bearer ak_...` from your server; create a new key if it was revoked |
| HTTP `403 ip_not_allowed`                                        | Request came from an IP outside the key's allowlist                           | Call from an allowed address or clear the allowlist in [API keys](../dashboard/api-keys.md)    |
| HTTP `403 scope_denied`                                          | Key lacks `payments:read` (merchant) or `payments:write` (settle)             | Add the scope to the key, or use a key that has it                                             |
| HTTP `403 account_not_safe`                                      | Account disabled                                                              | Contact support                                                                                |

## `settlement_pending`

`settlement_pending` means the transaction **was broadcast** but its receipt
did not arrive within the settle timeout (default 60 s). The response still
carries `transaction` — the hash to watch.

```json
{ "success": false, "errorReason": "settlement_pending",
  "transaction": "0x…", "network": "eip155:137" }
```

**What to do:**

1. Do **not** treat it as a payment failure — the on-chain transfer may still
   confirm.
2. Retrying `POST /x402/settle` with the same authorization is safe: the
   deterministic `payment_id` makes settle idempotent and a repeat returns the
   existing record.
3. Confirm the final state from your own payment records and
   [webhooks](../webhooks/overview.md) — payment status tracking, not the HTTP
   response, is the authority.

A broadcast that never left the node instead records the payment state as
`failed`; that one does need a fresh authorization.

## Wrong network or amount

- **Network:** the offer's `network` must be a CAIP-2 network the facilitator
  supports — production serves `eip155:137` (Polygon mainnet, USDC). Only
  networks listed by `GET /x402/supported` are accepted; anything else is
  rejected with `invalid_network`.
- **Amount:** `build_amount(price, decimals)` converts to atomic units once —
  `build_amount("0.05", 6) == "50000"`. The SDK compares the signed `value` to
  the offer **byte-for-byte**: same string, same offer, no float arithmetic, no
  leading zeros.
- **Token:** `token.address`, `decimals`, `name`, and `version` must all match
  the token the facilitator verifies against. `name`/`version` are part of the
  signed EIP-712 domain.

## Facilitator unreachable

The two layers react differently, by design:

| Layer              | Result                                                                                            |
| ------------------ | ------------------------------------------------------------------------------------------------- |
| FastAPI facade     | `503` with `Retry-After: 5` and an RFC 7807 body (`code: facilitator_unavailable`); detail logged |
| `require_payment`  | `402` containing the `FacilitatorError` text — never a `5xx`                                       |

Check:

1. `facilitator_url` reachability from your server (trailing `/` is fine, it
   is normalized).
2. That your key is valid, not revoked, carries the required scope
   (`payments:read` for `/x402/merchant`, `payments:write` for `/x402/settle`),
   and that the calling IP is allowed by the key.
3. That you reuse connections — the facade does; `require_payment` needs an
   explicit shared `client=`.

!!! warning "Scrub error text before returning it"

    Middleware `FacilitatorError` text can include facilitator URLs. If your API
    surface is public, map it to a generic client error and log the detail
    server-side. The facade already sanitizes this.

## Facade returns 503

`X402` answers `503` with an `application/problem+json` body when it cannot
price or verify a request. The body carries `code`, `trace_id` and, where
applicable, `retry_after`.

| Code                     | Cause                                                                        | Fix                                                                    |
| ------------------------ | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `facilitator_unavailable`| Facade not started, bootstrap failed, facilitator unreachable, replay store error | Wire `lifespan`, make `from_aneepay` reachable, or use `from_config`   |
| `configuration_error`    | An offer could not be built at request time (for example a callable price raised) | Fix the pricing function or the `PaymentConfig`                    |

Related client-facing `402` errors that are not facilitator codes:

| Error                 | Meaning                                                                 |
| --------------------- | ----------------------------------------------------------------------- |
| `payment_invalid`     | Local validation failed, or `/verify` rejected; the upstream reason is logged only |
| `payment_already_used`| The same authorization was already presented (replay guard)             |
| `settlement_failed`   | `/settle` rejected the payment; the paid body was discarded             |

Hook exceptions are **not** errors: `on_event` / `on_settled` failures are
logged and ignored, so they can never change a response or fail a payment.

## Config and amount errors (build time)

| Error             | Cause                                                                                                                                                         |
| -------           | -------                                                                                                                                                       |
| `ConfigError`     | Invalid `PaymentConfig`: bad UUID, network not matching `^eip155:\d+$`, `pay_to` not `^0x[a-fA-F0-9]{40}$`, empty `accepts`, unknown field (`extra="forbid"`) |
| `AmountError`     | Float expression passed (`0.1 + 0.2`), negative price, unparseable string, precision beyond `decimals`                                                        |
| `ValidationError` | Facilitator replied with a field this SDK version does not know — a **version-skew signal**: upgrade `aneepay-x402`                                           |

## Known limitations

The 0.3.0 beta has a deliberately small surface, and the maintained list lives
in [Behavior and caveats](behavior.md). The three that cause the most support
traffic:

| Limitation                   | Detail                                                                                                                                                     |
| ------------                 | --------                                                                                                                                                   |
| Handler runs before settle   | If settlement then fails, the handler already ran: make paid handlers **idempotent** on `PAYMENT-RESPONSE`/transaction; there is no refund path in the SDK |
| Single offer enforced        | Only `accepts[0]` of an offer is checked — configure one asset per route                                                                                   |
| Replay store is process-local| The default `MemoryReplayStore` cannot see another worker's reservations; a multi-worker deployment needs a shared store or relies on the facilitator and chain |

## Getting help

- Account and payments: [FAQ](../faq.md), [support](../getting-started/account-setup.md).
- Endpoint shapes: [Facilitator API](facilitator-api.md) and the
  [API reference](../api/overview.md).
- Include: SDK version, `network`, the error code or `request_id`, and whether
  the failure was local, at `/verify`, or at `/settle`.

## Related sections

- [SDK quickstart](quickstart-sdk.md) — configuration reference.
- [FastAPI integration](fastapi.md) — response codes and hooks.
- [Behavior and caveats](behavior.md) — the complete limitation list.
- [Testing](testing.md) — reproduce a failure offline first.
- [Security](security.md) — why the checks exist.
