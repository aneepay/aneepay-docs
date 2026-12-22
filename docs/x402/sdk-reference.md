---
title: SDK reference
description: Reference the public surface of aneepay-x402 beta, including imports, configuration models, builders, amount helpers, middleware, and errors.
---

# SDK reference

Complete reference for the public surface of `aneepay-x402` **beta (0.3.0)**.
For task-oriented guidance see the [SDK quickstart](quickstart-sdk.md) and
[FastAPI integration](fastapi.md); for the contract behind these APIs see
[Behavior and caveats](behavior.md).

!!! warning "Beta"

    The package is beta: API and error messages may change before 1.0. The
    declared support matrix is Python 3.11–3.14, wire v2, scheme `exact`,
    EVM networks only.

## Imports

Everything below is importable from the package root unless stated otherwise.

```python
from x402_sdk import (
    X402FacilitatorClient,
    PaymentConfig,
    TokenConfig,
    require_payment,
    build_amount,
    parse_amount,
    build_requirements,
    build_resource_info,
    build_payment_required,
    build_payment_request,
    encode_payment_required_header,
    encode_payment_response_header,
    decode_payment_signature_header,
    MemoryReplayStore,
    ReplayStore,
    derive_payment_id,
    to_wire,
)
```

`x402_sdk.fastapi` is a separate module behind the optional `fastapi` extra.

## Configuration models

### `TokenConfig`

```python
TokenConfig(*, address: str, decimals: int = 6, name: str, version: str = "2")
```

| Field      | Type  | Default | Notes                                                              |
| ---------- | ----- | ------- | ------------------------------------------------------------------ |
| `address`  | `str` | —       | ERC-20 contract, `^0x[a-fA-F0-9]{40}$`                             |
| `decimals` | `int` | `6`     | `0 <= decimals <= 36`; drives price → atomic conversion            |
| `name`     | `str` | —       | EIP-712 domain **name** of the token; must match the contract      |
| `version`  | `str` | `"2"`   | EIP-712 domain **version**; a string, not an integer               |

`name` and `version` are signed over by the payer. A mismatch makes every
signature fail verification — they are security parameters, not labels. USDC
on Polygon mainnet is `("USD Coin", "2")`.

### `PaymentConfig`

```python
PaymentConfig(
    *, facilitator_url: str, account_id: UUID | str, api_key: str, network: str,
    pay_to: str, token: TokenConfig,
    resource_url: str | None = None,
    description: str | None = None,
    mime_type: str = "application/json",
    max_timeout_seconds: int = 60,
    supported_path: str = "/x402/supported",
    merchant_path: str = "/x402/merchant",
    verify_path: str = "/x402/verify",
    settle_path: str = "/x402/settle",
    request_timeout_seconds: float = 10.0,
)
```

| Field                     | Type               | Default             | Notes                                                                 |
| ------------------------- | ------------------ | ------------------- | --------------------------------------------------------------------- |
| `facilitator_url`         | `str`              | —                   | Base URL; a trailing `/` is normalized away                           |
| `account_id`              | `UUID`             | —                   | The account you expect the key to resolve to; a `str` is coerced to `UUID` |
| `api_key`                 | `str`              | —                   | `ak_...` key sent as `Authorization: Bearer`; never log or commit it  |
| `network`                 | `str`              | —                   | CAIP-2, must match `^eip155:\d+$`                                     |
| `pay_to`                  | `str`              | —                   | Gateway clone address, `^0x[a-fA-F0-9]{40}$` — not your own wallet    |
| `token`                   | `TokenConfig`      | —                   | Asset to charge                                                       |
| `resource_url`            | `str \| None`      | `None`              | Default `ResourceInfo.url`; required to build an offer                |
| `description`             | `str \| None`      | `None`              | Default `ResourceInfo.description`                                    |
| `mime_type`               | `str`              | `"application/json"`| Default `ResourceInfo.mimeType`                                       |
| `max_timeout_seconds`     | `int`              | `60`                | `maxTimeoutSeconds` in the offer; `>= 1`                              |
| `supported_path`          | `str`              | `/x402/supported`   | Override if the facilitator is mounted elsewhere                      |
| `merchant_path`           | `str`              | `/x402/merchant`    | Bootstrap endpoint used by `X402.from_aneepay`                        |
| `verify_path`             | `str`              | `/x402/verify`      |                                                                       |
| `settle_path`             | `str`              | `/x402/settle`      |                                                                       |
| `request_timeout_seconds` | `float`            | `10.0`              | Timeout per facilitator call; `> 0`                                   |

Read-only URL properties: `supported_url`, `merchant_url`, `verify_url`,
`settle_url` — each `facilitator_url.rstrip("/") + path`.

Both models use `extra="forbid"`: an unknown key is a `ValidationError` at
construction, not a silent ignore. Treat the config as an immutable snapshot;
build a new one (and rebuild the offers) to change a value.

## Offer and payload builders

```python
build_requirements(config, *, price, max_timeout_seconds=None) -> PaymentRequirements
build_resource_info(config, *, resource_url=None, description=None, mime_type=None) -> ResourceInfo
build_payment_required(config, *, price, resource=None, error=None, max_timeout_seconds=None) -> PaymentRequired
build_payment_request(payment_payload, payment_requirements) -> PaymentRequest
```

| Function               | Behavior                                                                                                                                       |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `build_requirements`   | `scheme="exact"`, network/asset/`pay_to` from config, `amount=build_amount(price, token.decimals)`, `maxTimeoutSeconds` override or config value, `extra` = token `name`/`version` plus `assetTransferMethod: "eip3009"` |
| `build_resource_info`  | Per-field fallback to `config.resource_url` / `config.description` / `config.mime_type`. Raises `ConfigError("resource_url is required to build PaymentRequired")` when no URL is available |
| `build_payment_required` | Combines the two. `error` is injected into the body and the `PAYMENT-REQUIRED` header, and omitted entirely when `None`                      |
| `build_payment_request` | The `/x402/verify` and `/x402/settle` body: `{x402Version, paymentPayload, paymentRequirements}`                                             |

All arguments after `config` are keyword-only. Build each offer **once at
startup**, not per request.

## Amount helpers

```python
build_amount(price: Decimal | int | str, decimals: int) -> str
parse_amount(amount: str | int, decimals: int) -> Decimal
```

`build_amount` converts human units to atomic units **as a string** and raises
`AmountError` when the price is negative, not a valid decimal number (`"abc"`,
`""`, `None`), or carries more precision than `decimals` allows. Conversion is
`Decimal(str(price))`, so `"0.1"`, `1`, and `Decimal("0.1")` behave
identically — and float arithmetic does not:

```python
build_amount("0.01", 6)  # "10000"
build_amount(1, 6)  # "1000000"
build_amount(0.1, 6)  # "100000"   (str(0.1) == "0.1")
build_amount("1e-3", 6)  # "1000"
build_amount(0.1 + 0.2, 6)  # AmountError
```

**Never pass a float expression.** This is the most common integration bug in
x402 pricing.

`parse_amount` is the inverse for display and accounting. It does not require
an integer value: `parse_amount("10000.5", 6) == Decimal("0.0100005")`.

## Header codecs

```python
encode_payment_required_header(required: PaymentRequired) -> str
encode_payment_response_header(response: SettleResponse) -> str
decode_payment_signature_header(value: str) -> PaymentPayload
```

All three are **base64 of compact JSON** (`separators=(",", ":")`, no
whitespace). `decode_payment_signature_header` converts every failure — bad
base64, bad JSON, schema mismatch — into `PaymentError` with a message safe to
return to the client. It never raises `binascii.Error` or
`pydantic.ValidationError`.

## Middleware

```python
require_payment(
    config: PaymentConfig,
    payment_required: PaymentRequired,
    *,
    client: X402FacilitatorClient | None = None,
) -> Callable[[Request, Callable[[Request], Awaitable[Response]]], Awaitable[Response]]
```

Returns a Starlette-style HTTP dispatch coroutine. At construction time it
raises `ConfigError` if `payment_required.accepts` is empty and pins
enforcement to **`accepts[0]`**.

Per request the order is: missing `PAYMENT-SIGNATURE` → `402` → decode → local
validation → `/verify` → (invalid) `402` → your handler → (status `>= 400`)
pass through without settling → `/settle` → (failed) `402` → otherwise `200`
with `PAYMENT-RESPONSE`.

Local validation rejects, in this order: a non-`exact` scheme, wrong network,
wrong `asset`, wrong `payTo` (case-insensitive), an `amount` that is not
byte-identical to the offer, `authorization.to != config.pay_to`
(case-insensitive), and `authorization.value != requirements.amount` (exact).

The middleware has **no replay store**; the FastAPI facade adds one. It is for
Starlette-only applications and custom ASGI stacks. Route filtering is your
responsibility — it enforces the offer for every request it sees.

### Client lifecycle

| What you pass            | Who closes it                                                        |
| ------------------------ | -------------------------------------------------------------------- |
| `client=None`            | The SDK creates a fresh `httpx.AsyncClient` per request and closes it |
| `client=X402FacilitatorClient(...)` | You own it; call `aclose()` on shutdown                    |
| An object duck-typed with `verify`, `settle`, `aclose` | You own it; the SDK only calls those three methods |

Only `verify`, `settle`, and `aclose` are required — that is the seam the test
suite fakes. Passing a shared client avoids a TLS handshake per paid request.

## Facilitator client

```python
X402FacilitatorClient(config: PaymentConfig | FacilitatorEndpoints, client: httpx.AsyncClient | None = None)

await client.supported() -> SupportedResponse
await client.merchant() -> MerchantResponse
await client.verify(request) -> VerifyResponse
await client.settle(request) -> SettleResponse
await client.aclose() -> None
client.rebind(config) -> None
```

| Method      | HTTP                                      | Notes                                              |
| ----------- | ----------------------------------------- | -------------------------------------------------- |
| `supported` | `GET {supported_url}`                     | Public; the key is still sent                      |
| `merchant`  | `GET {merchant_url}`                      | Requires `payments:read`; your clone, asset, decimals and token domain |
| `verify`    | `POST {verify_url}`                       | Public; the key is still sent                      |
| `settle`    | `POST {settle_url}`                       | Requires `payments:write`; determines the account  |
| `aclose`    | —                                         | Idempotent; never closes a client you passed in    |

Every call carries `Authorization: Bearer {api_key}`; the two public endpoints
ignore it. The account is derived from the key, so `account_id` in the config is
an expected value, not a credential: bootstrap compares it with the `accountId`
that `/x402/merchant` returns and fails with `ConfigError` on a mismatch.

- Transport failures and HTTP `>= 400` become `FacilitatorError` with the URL
  and response text in the message.
- A **malformed response body** (valid JSON, wrong shape) raises
  `pydantic.ValidationError`, not `FacilitatorError` — the models are validated
  after the HTTP check. Catch both if the facilitator may be misconfigured or
  version-skewed.
- `async with X402FacilitatorClient(config) as client:` is supported.
- `rebind` repoints an existing session at a resolved config while keeping its
  connection pool (used by bootstrap).

`FacilitatorEndpoints` (import from `x402_sdk.client`) is a small dataclass with
`facilitator_url`, `account_id`, `api_key`, `request_timeout_seconds`,
`supported_path`, `merchant_path`, `verify_path`, and `settle_path`. It lets
bootstrap talk to the facilitator before a full `PaymentConfig` exists; the API
key is what authenticates the bootstrap call.

## Replay protection

```python
derive_payment_id(network: str, payer: str, nonce: str) -> str
MemoryReplayStore()
ReplayStore  # typing.Protocol
```

`derive_payment_id` returns
`sha256(f"{network}:{payer.lower()}:{nonce.lower()}")[:32]`. The key is stable
across retries of the same authorization and unrelated to the amount.

`ReplayStore` is the storage seam:

| Method                                     | Contract                                                        |
| ------------------------------------------ | --------------------------------------------------------------- |
| `reserve(payment_id, *, ttl_seconds=3600)` | Atomically claim the key; `False` if already known              |
| `mark_settled(payment_id)`                 | Record an on-chain settlement                                   |
| `mark_failed(payment_id)`                  | Record a failed attempt after reservation                       |
| `release(payment_id)`                      | Drop a reservation that never reached settlement                |
| `state(payment_id)`                        | `ReplayState` or `None`                                          |

`ReplayState` is `in_flight`, `settled`, or `failed`.

`MemoryReplayStore` is a process-local dict guarded by an `asyncio.Lock`. A
multi-worker deployment needs a shared implementation (Redis, a database);
otherwise each worker can reserve the same authorization once. A store that
raises propagates the error, and the facade fails closed with `503` rather than
guessing.

## Errors

```text
X402Error                       base class
├── ConfigError                 bad or insufficient configuration
├── AmountError                 price → atomic conversion failed
├── PaymentError                malformed PAYMENT-SIGNATURE header
│   └── ReplayError             authorization already reserved or reused
├── FacilitatorError            facilitator transport or HTTP failure
└── SettlementError             settlement failed without a protocol reason
```

| Error              | Where it surfaces                                                        |
| ------------------ | ------------------------------------------------------------------------ |
| `ConfigError`      | Synchronously at build time: invalid config, empty `accepts`, bad price   |
| `AmountError`      | Synchronously at build time, from `build_amount`                          |
| `PaymentError`     | As a `402` with a client-safe message                                     |
| `ReplayError`      | As a `402 payment_already_used` in the FastAPI facade                     |
| `FacilitatorError` | As a `402` (middleware) or `503` problem document (facade)                |
| `SettlementError`  | As a settlement failure in integrations that distinguish it               |

## Wire models

The models in `x402_sdk.schemas` are a vendored copy of the facilitator
contract, pinned by a contract test. They are strict: `extra="forbid"`. Models
accept both Python names (`pay_to`) and wire aliases (`payTo`); serialize with
`to_wire(model)` to get camelCase with `None` dropped.

| Model                      | Wire keys                                                                 | Notes                                                              |
| -------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `ResourceInfo`             | `url`, `description`, `mimeType`, `serviceName`, `tags`, `iconUrl`        | `url` required; `serviceName` ≤ 32, `tags` ≤ 5, `iconUrl` ≤ 2048   |
| `Extension`                | `info`, `schema`                                                          | One entry of an `extensions` map                                   |
| `PaymentRequirementsExtra` | `name`, `version`, `assetTransferMethod`                                  | `extra="allow"`; `assetTransferMethod` defaults to `eip3009`        |
| `PaymentRequirements`      | `scheme`, `network`, `amount`, `asset`, `payTo`, `maxTimeoutSeconds`, `extra` | `amount` is a string                                            |
| `PaymentRequired`          | `x402Version`, `error`, `resource`, `accepts`, `extensions`               | `x402Version` is `Literal[2]`                                      |
| `Eip3009Authorization`     | `from`, `to`, `value`, `validAfter`, `validBefore`, `nonce`               | Times and nonce are strings                                        |
| `ExactEvmPayload`          | `signature`, `authorization`                                              | 65-byte EIP-712 signature                                          |
| `PaymentPayload`           | `x402Version`, `resource`, `accepted`, `payload`, `extensions`            | What the client signs and sends                                    |
| `PaymentRequest`           | `x402Version`, `paymentPayload`, `paymentRequirements`                    | Body of `/verify` and `/settle`                                    |
| `VerifyResponse`           | `isValid`, `invalidReason`, `payer`, `extensions`, `extra`                |                                                                    |
| `SettleResponse`           | `success`, `errorReason`, `payer`, `transaction`, `network`, `amount`, `extensions` | `transaction` required, may be empty                      |
| `SupportedKind`            | `x402Version`, `scheme`, `network`, `extra`                               |                                                                    |
| `SupportedResponse`        | `kinds`, `extensions`, `signers`                                          | `signers` maps patterns like `eip155:*` to addresses               |

`VerifyRequest` and `SettleRequest` are aliases of `PaymentRequest`.

Constants: `X402_VERSION = 2`, `SCHEME_EXACT = "exact"`,
`ASSET_TRANSFER_METHOD_EIP3009 = "eip3009"`,
`HEADER_PAYMENT_REQUIRED = "PAYMENT-REQUIRED"`,
`HEADER_PAYMENT_SIGNATURE = "PAYMENT-SIGNATURE"`, and
`HEADER_PAYMENT_RESPONSE = "PAYMENT-RESPONSE"`.

`ResourceInfo`, `Extension`, `PaymentRequirementsExtra`, `Eip3009Authorization`,
`ExactEvmPayload`, `PaymentRequest`, `VerifyRequest`, `SettleRequest`,
`SupportedKind`, `SupportedResponse`, and `HEADER_PAYMENT_RESPONSE` are **not**
re-exported at the package root — import them from `x402_sdk.schemas`.

Adding a field to this contract means editing `schemas.py` **and**
`tests/test_wire_contract.py` in the same commit.

## Related sections

- [FastAPI integration](fastapi.md) — bootstrap, pricing, hooks, discovery.
- [Protocol and wire](protocol-and-wire.md) — the documents these models carry.
- [Behavior and caveats](behavior.md) — the contract that constrains all of it.
