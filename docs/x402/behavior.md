---
title: Behavior and caveats
description: Review production behavior and caveats for x402 on AneePay, including payment flow, amounts and tokens, transport failures, and known limitations.
---

# Behavior and caveats

These are the production details that bite. None of them are bugs: they are
consequences of the design, and they are part of the contract for
`aneepay-x402` **beta (0.3.0)**.

## The payment flow

1. **The handler runs before settlement.** A request that passes verification
   but fails settlement returns `402` *after* side effects already happened
   (row written, job enqueued). The SDK has no refund or compensation path.
   Make paid handlers idempotent on `PAYMENT-RESPONSE` / `transaction`, or
   settle through your own pre-authorization step.

2. **Downstream errors are never settled.** If the handler returns `>= 400`,
   the response passes through verbatim — no `/settle`, no `PAYMENT-RESPONSE`,
   and the verified authorization is dropped instead of settled. Clients must
   retry with a fresh authorization.

3. **Only `accepts[0]` is enforced.** Even if an offer advertises several
   options, the middleware and the facade compare the client's `accepted`
   against `accepts[0]`. Instantiate one enforcement per option, or verify
   `accepted` yourself and call the facilitator client directly.

4. **`/verify` is on the hot path.** It is a network round trip before your
   handler on every paid request and the main latency contributor. Budget for
   it and set `request_timeout_seconds` accordingly.

5. **Timeouts apply per facilitator call.** There are up to two calls per paid
   request, so the worst case is roughly twice `request_timeout_seconds`.

6. **There is no cancellation of on-chain work.** If the client disconnects
   after settlement starts, the facilitator may still submit the transaction.
   The SDK does not attempt to reverse it.

## Amounts, tokens, and offers

1. **`amount` comparison is a string comparison.** A client sending `"10000"`
   for an offered `"10000"` passes; a numerically equal but differently
   formatted value (`"010000"`, `"10000.0"`, `"1e4"`) is rejected locally.
   `build_amount` output is the canonical form.

2. **`token.name` and `token.version` are part of the signature.** They are not
   cosmetic. USDC is `("USD Coin", "2")`; a token with different EIP-712 domain
   fields produces authorizations the facilitator rejects. `version` is a
   string, not an integer.

3. **The config is a snapshot.** `PaymentConfig` is a pydantic model; treat it
   as immutable after startup. Changing the facilitator URL, account, or token
   means building a new config — and re-deriving the offers, because the token
   fields are baked into them.

4. **The `402` body and header are the same document.** The header is the
    base64 of the compact JSON body, not a reduced projection. Anything in the
    body (including `error`) is in the header.

5. **Unknown wire fields are rejected.** The vendored schemas use
    `extra="forbid"`, so a newer facilitator that adds a field produces a
    `ValidationError` instead of being silently ignored. Treat it as a
    version-skew signal and upgrade the SDK.

## Transport and failures

1. **A new `httpx.AsyncClient` per request when you do not pass one.** The
    middleware path creates and closes a client per paid request: a fresh
    connection pool and TLS handshake every time. Share a client in
    production. The FastAPI facade owns one client for the application
    lifetime.

2. **`FacilitatorError` text is echoed to the caller by the middleware.** The
    `402 error` field contains the facilitator URL and its HTTP body. Useful
    for debugging, but it can leak internal topology — log it server-side and
    scrub it in production if your threat model requires it. The FastAPI
    facade maps the same condition to a sanitized `503` problem document.

3. **Facilitator outages become `402` in the middleware, `503` in the
    facade.** A dead or slow facilitator yields `402` (with the transport error
    text) from `require_payment`, which reads as "cannot be paid for right
    now". The facade answers `503` + `Retry-After` with an RFC 7807 body. If
    you need that behavior with the middleware, wrap the dispatch and inspect
    the response yourself.

## Known limitations

| Limitation                    | Detail                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Replay store is process-local | The default `MemoryReplayStore` cannot see another worker's reservations. A multi-worker deployment needs a shared `ReplayStore`; a Redis adapter is still pending |
| Single requirement            | Only `accepts[0]` is enforced, in both layers                                                                 |
| String amounts                | Exactly one representation is valid; `"010000"` is rejected even though it equals `10000`                     |
| No retries or backoff         | A facilitator outage is a `402` (middleware) or `503` (facade) with a fixed `Retry-After`; there is no retry loop |
| Handler before settlement     | A settlement failure can follow side effects that already happened                                            |
| Discovery scope               | `/.well-known/x402` is built from OpenAPI; a mounted sub-application reports paths without the mount prefix    |
| Metered billing, refunds      | `per="token"` is rejected with `ConfigError`; refunds and compensation are out of scope for 0.3               |
| Wire v2 only                  | No v1 adapter, no non-EVM networks, no non-`exact` schemes                                                    |
| HTTP only                     | The MCP transport layer is deferred (ADR 0001)                                                                |

The test matrix that guards this behavior is documented in [Testing](testing.md).
Operational symptoms and fixes are in [Troubleshooting](troubleshooting.md).

## Related sections

- [Protocol and wire](protocol-and-wire.md) — the documents involved.
- [FastAPI integration](fastapi.md) — how the facade maps failures.
- [Security](security.md) — why the flow is ordered this way.
