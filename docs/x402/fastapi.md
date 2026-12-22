---
title: FastAPI integration
description: Integrate x402_sdk.fastapi to turn routes into paid endpoints, covering configuration, pricing, discovery, hooks, errors, and replay protection.
---

# FastAPI integration

`x402_sdk.fastapi` is the primary integration layer: it turns a route into a
paid route, publishes the payment data to OpenAPI and `/.well-known/x402`, and
runs the whole verify → serve → settle flow inside a FastAPI `APIRoute`. It
requires the optional extra:

```bash
pip install "aneepay-x402[fastapi]"
```

Importing `x402_sdk.fastapi` without the extra raises an `ImportError` that
names that command. Importing `x402_sdk` itself never needs FastAPI.

## Minimal integration

```python
from fastapi import FastAPI
from x402_sdk.fastapi import X402

x402 = X402.from_aneepay(account_id="00000000-0000-4000-8000-000000000001")
app = FastAPI(lifespan=x402.lifespan)
x402.install(app)


@app.get("/premium")
@x402.paid("0.05")
async def premium() -> dict[str, str]:
    return {"data": "paid content"}
```

Three ordering rules matter:

1. `install()` runs **before** routes are registered — FastAPI resolves the
   route class at registration time.
2. `lifespan=x402.lifespan` starts the facade; without it, paid routes answer
   `503` and the process never becomes ready.
3. `@x402.paid(...)` sits **below** the route decorator, so the price belongs to
   the endpoint FastAPI registers.

## Bootstrap and configuration

### From an AneePay account

```python
X402.from_aneepay(
    account_id: UUID | str,
    *,
    facilitator_url: str = "https://api.aneepay.com",
    network: str | None = None,
    resource_url: str | None = None,
    description: str | None = None,
    mime_type: str = "application/json",
    max_timeout_seconds: int = 60,
    request_timeout_seconds: float = 10.0,
    replay_store: ReplayStore | None = None,
) -> X402
```

No I/O happens in `from_aneepay`. On startup the facade calls
`GET /x402/merchant` and `GET /x402/supported`, validates the account, the
clone address, the transfer method and the capability list, then builds the
`PaymentConfig` from the response. `network` is optional when the account
exposes exactly one serviceable network; pass it to choose among several.

Startup failures (unknown account, unsupported network, unreachable
facilitator) raise at application startup — fail fast rather than serving a
half-configured payment path.

### Offline configuration

```python
from x402_sdk import PaymentConfig, TokenConfig
from x402_sdk.fastapi import X402

x402 = X402.from_config(
    PaymentConfig(
        facilitator_url="https://api.aneepay.com",
        account_id="00000000-0000-4000-8000-000000000001",
        network="eip155:137",
        pay_to="0x1111111111111111111111111111111111111111",
        token=TokenConfig(
            address="0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359",
            decimals=6,
            name="USD Coin",
        ),
        resource_url="https://api.example.com",
    ),
)
```

`from_config` needs no startup call and no network: it is the path for tests
and for deployments that already know the token and recipient. Because the
configuration is complete at registration time, every priced route publishes
its payment data to OpenAPI immediately. With `from_aneepay`, OpenAPI is
updated after startup resolves the config.

Field-by-field definitions are in the [SDK reference](sdk-reference.md#configuration-models).

## Pricing

```python
@app.get("/report/{report_id}")
@x402.paid("0.05")
async def report(report_id: int) -> dict[str, int]:
    return {"report": report_id}


@app.get("/quote")
@x402.paid(lambda request: quote_price(request))
async def quote() -> dict[str, str]:
    ...
```

Prices are `str`, `int`, or `Decimal` — never floats. A float is rejected with
`ConfigError` at registration time because binary float arithmetic in a pricing
path is a rounding bug. Converted to atomic units by `build_amount`, a price of
`"0.05"` with 6 decimals becomes `"50000"`.

`@x402.paid` accepts per-route overrides:

| Argument              | Default             | Meaning                                         |
| --------------------- | ------------------- | ----------------------------------------------- |
| `per`                 | `"request"`         | Billing unit. Only `"request"` exists in 0.3; anything else raises `ConfigError` |
| `max_timeout_seconds` | config value (`60`) | Payment window for this route                   |
| `description`         | route summary       | `ResourceInfo.description`                      |
| `mime_type`           | config value        | `ResourceInfo.mimeType`                         |

Path parameters, router prefixes, and mounted applications are supported:
build offers with `resource_url` templates or rely on the discovery document,
which reflects the actual route path.

### Routers and mounted apps

```python
router = APIRouter(prefix="/v1")
x402.install_router(router)   # before adding routes to the router
app.include_router(router)
```

A mounted sub-application installs its own facade:

```python
sub = FastAPI()
sub_x402 = X402.from_config(config)
sub_x402.install(sub)
app.mount("/sub", sub)
```

`/.well-known/x402` of the sub-application reports its own path templates
without the mount prefix. Consumers must resolve them relative to the mount
point.

## Discovery and OpenAPI

### `/.well-known/x402`

The facade registers `GET /.well-known/x402` (excluded from the schema). While
the facade is unstarted it answers `503`; once ready it lists every paid route:

```json
{
  "x402Version": 2,
  "resources": [
    {
      "path": "/premium",
      "resource": "https://api.example.com/premium",
      "price": "0.05",
      "amount": "50000",
      "network": "eip155:137",
      "asset": "0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359",
      "payTo": "0x1111111111111111111111111111111111111111",
      "description": "Premium dataset",
      "mimeType": "application/json"
    }
  ]
}
```

A callable price is published as `"price": "dynamic"` — the amount cannot be
known before the request. The facilitator URL and account id are never
published.

The document is built from each application's OpenAPI schema, so router
prefixes are reflected. Duplicate paths across installed applications are
listed once.

### OpenAPI

Each paid operation gains:

- a `402` response documented with the `PaymentRequired` schema;
- an `x-payment-info` extension with `price`, `amount`, `network`, `asset`,
  `payTo`, `description`, and `mimeType`.

Merchants can therefore generate client code and pricing pages from the same
schema, without hardcoding offers.

## Hooks

```python
@x402.on_settled
async def record(event: SettledEvent) -> None:
    await ledger.append(event.payment_id, event.transaction)


@x402.on_event
def observe(event: PaymentEvent) -> None:
    log.info("x402 %s %s", event.name, event.outcome)
```

Hooks may be sync or async and run after the response is built. A hook that
raises is logged and ignored: it cannot fail a payment or change the response.

`SettledEvent` is delivered once per successful settlement:

| Field         | Meaning                                              |
| ------------- | ---------------------------------------------------- |
| `payment_id`  | Replay key of the settled authorization              |
| `transaction` | On-chain transaction (may be empty)                  |
| `payer`       | Payer address recovered by the facilitator, if known |
| `route`       | Path template of the paid route                      |
| `price`       | Price configured on the route, as configured         |
| `network`     | CAIP-2 network of the settlement                     |
| `asset`       | Token contract address                               |
| `settled_at`  | Timezone-aware timestamp                             |

`PaymentEvent` is the lifecycle stream for `on_event`:

| Field         | Meaning                                                                 |
| ------------- | ----------------------------------------------------------------------- |
| `name`        | `payment_required`, `verify_succeeded`, `verify_failed`, `replay_rejected`, `facilitator_error`, `settlement_failed`, `settled` |
| `trace_id`    | Request correlation id                                                  |
| `payment_id`  | Replay key, present once the payload was decoded                        |
| `route`       | Path template                                                           |
| `network`     | CAIP-2 network of the accepted requirement                              |
| `amount`      | Atomic amount                                                           |
| `asset`       | Token contract address                                                  |
| `payer`       | Payer address, when known                                               |
| `outcome`     | Short machine-readable outcome                                          |
| `transaction` | Settlement transaction, when settled                                    |
| `duration_ms` | Time spent in the payment flow                                          |

Hooks are observability and bookkeeping, not a transaction boundary. If a hook
writes to your database, make it idempotent on `payment_id`.

## Merchant-visible errors

| Situation                               | Response                                                                 |
| --------------------------------------- | ------------------------------------------------------------------------ |
| No or invalid `PAYMENT-SIGNATURE`       | `402` with the x402 `PaymentRequired` body and `PAYMENT-REQUIRED` header |
| Signature does not match the offer      | `402`, `error: payment_invalid` (local check, no facilitator call)       |
| Facilitator rejects the payment         | `402`, generic `payment_invalid` — the upstream reason is logged, not returned |
| Authorization already presented         | `402`, `payment_already_used`                                            |
| Endpoint raised or returned `>= 400`    | The endpoint's own response; nothing is settled                          |
| Settlement rejected                     | `402`, `settlement_failed`; the paid body is discarded                   |
| Facilitator or replay store unavailable | `503` + `Retry-After` and an RFC 7807 problem document                   |
| Facade not started                      | `503`, so a misconfigured deployment cannot serve for free                |

Only a small set of facilitator reason codes (for example
`insufficient_funds` or `invalid_exact_evm_payload_signature`) is safe to echo.
Everything else is replaced with `payment_invalid`, and the original is logged
with the trace id.

### Problem documents

`503` responses follow RFC 7807 with `application/problem+json`:

```json
{
  "type": "https://aneepay.com/problems/facilitator_unavailable",
  "title": "Payment service unavailable",
  "status": 503,
  "detail": "The payment facilitator is temporarily unavailable",
  "instance": "/premium",
  "code": "facilitator_unavailable",
  "trace_id": "5f0c2a1e9b3d4c6a",
  "retry_after": 5
}
```

`Retry-After: 5` is sent as a header as well. `detail` never contains the
facilitator URL or response body.

### Request ids

`X-Request-ID` is accepted when it is 8–128 characters of `[A-Za-z0-9._:-]`;
otherwise a trace id is generated. It appears in logs and problem documents,
never in the paid response body.

## Replay protection

Before verification, the facade reserves the authorization in a `ReplayStore`
using `derive_payment_id(network, payer, nonce)`. A second presentation of the
same authorization is rejected with `402 payment_already_used` without calling
the facilitator or the handler.

The reservation is released when verification rejects the payment, the handler
raises, or the handler returns `>= 400`; it is marked failed when settlement
fails, and settled on success. The store TTL is `max_timeout_seconds + 60`.

The default `MemoryReplayStore` is process-local. A multi-worker deployment
needs a shared store — see the [SDK reference](sdk-reference.md#replay-protection).
If the store raises, the facade fails closed with `503`.

## Related sections

- [SDK quickstart](quickstart-sdk.md) — first paid route end to end.
- [SDK reference](sdk-reference.md) — every signature and default.
- [Behavior and caveats](behavior.md) — what the flow guarantees and what it does not.
