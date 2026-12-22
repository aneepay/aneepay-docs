---
title: SDK quickstart
description: Install aneepay-x402, configure the merchant SDK, add your first paid FastAPI route, verify it works, and protect a non-FastAPI ASGI app.
---

# SDK quickstart

`aneepay-x402` is the merchant-side Python SDK: it builds payment offers,
enforces payment on your routes, and talks to the AneePay facilitator. This
page gets one paid FastAPI route running. Reference material lives in
[FastAPI integration](fastapi.md) and the [SDK reference](sdk-reference.md).

!!! warning "Install the right package"

    `aneepay-x402` is **not** the upstream `x402` PyPI package. It targets the
    AneePay facilitator (`/x402/*` endpoints, account scoped by a Bearer API
    key), speaks wire v2 only, and is currently **beta (0.3.0)**.

## Install

```bash
pip install "aneepay-x402[fastapi]"
# or
uv add "aneepay-x402[fastapi]"
```

The extra pulls in FastAPI. For Starlette-only applications, install the core
package without it:

```bash
pip install aneepay-x402
```

Requires Python 3.11–3.14. The SDK is self-contained: `httpx`, `pydantic`, and
`starlette` are its only runtime dependencies.

## Prerequisites

| You need               | Where it comes from                                                          |
| ---------------------- | ---------------------------------------------------------------------------- |
| An AneePay account     | [Account setup](../getting-started/account-setup.md)                          |
| An API key             | [API keys](../dashboard/api-keys.md); the key, not the account UUID, is the credential |
| A gateway clone address| `GET /x402/merchant` with your key; use it as `pay_to`, not your own wallet   |
| A payer that can sign  | A wallet able to sign an EIP-3009 authorization for your token                |

`PaymentConfig.account_id` stays required: it is the account you expect the key
to resolve to, and startup fails if `GET /x402/merchant` answers with a
different id. Read the key from `ANEEPAY_API_KEY` in your environment rather
than hard-coding it.

## First paid route

```python
import os

from fastapi import FastAPI
from x402_sdk.fastapi import X402

x402 = X402.from_aneepay(
    account_id="00000000-0000-4000-8000-000000000001",
    api_key=os.environ["ANEEPAY_API_KEY"],
)
app = FastAPI(lifespan=x402.lifespan)
x402.install(app)


@app.get("/premium")
@x402.paid("0.05")
async def premium() -> dict[str, str]:
    return {"data": "paid content"}
```

What happens:

1. `from_aneepay` records the expected account id and the API key; no network
   call yet.
2. `lifespan` calls `GET /x402/merchant` and `GET /x402/supported` on startup,
   validates your clone, token, network, and capability, and builds the
   configuration. `/x402/merchant` is authenticated with the key, and the
   returned `accountId` must equal `account_id`.
3. `install()` swaps in a payment-aware route class, so it must run **before**
   routes are declared.
4. `@x402.paid("0.05")` marks the endpoint and sets the price. Apply it
   **below** `@app.get`.

If the facade is never started, paid routes answer `503` instead of serving
for free.

## Configure explicitly

If you already know the recipient and token — or want no startup call — build
the config yourself:

```python
import os

from fastapi import FastAPI
from x402_sdk import PaymentConfig, TokenConfig
from x402_sdk.fastapi import X402

config = PaymentConfig(
    facilitator_url="https://api.aneepay.com",
    account_id="11111111-1111-1111-1111-111111111111",
    api_key=os.environ["ANEEPAY_API_KEY"],
    network="eip155:137",
    pay_to="0x1111111111111111111111111111111111111111",
    token=TokenConfig(
        address="0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359",
        decimals=6,
        name="USD Coin",
        version="2",
    ),
    resource_url="https://api.example.com/report",
    description="Quarterly report",
)

x402 = X402.from_config(config)
app = FastAPI()
x402.install(app)
```

`PaymentConfig` is validated eagerly and uses `extra="forbid"`: a bad address,
a non-EVM network, an unknown field, a missing key, or a malformed account id
fails at construction, not on the first request. `pay_to` must be the clone
address returned by `GET /x402/merchant`; the deterministic address exists
before the contract is deployed (deployment happens lazily on first
settlement). `from_config` makes no startup call, so check `pay_to` against the
`/x402/merchant` response yourself; `api_key` is still required because every
settlement is authenticated with it.

!!! warning "`token.name` and `token.version` are signed"

    They are the EIP-712 domain fields of the token contract, not labels.
    USDC is `("USD Coin", "2")`. Wrong values make every signature fail
    verification.

## Verify it works

Start the service and request the paid route **without** a payment header:

```bash
curl -i https://<your-server>/premium
```

You should see:

```text
HTTP/1.1 402 Payment Required
content-type: application/json
PAYMENT-REQUIRED: eyJ4NDAyVmVyc2lvbiI6MiwicmVzb3VyY2UiOnsidXJsIjoiaHR0cHM6...
```

The body is the x402 `PaymentRequired` document; the header is the same JSON,
base64-encoded. If you get `200`, the route is not covered by the facade —
check the decorator order and that `install()` ran before the route was added.

A real x402 client performs the paid request: it signs the EIP-3009
authorization and retries with `PAYMENT-SIGNATURE`. A successful response is
your handler's body plus a `PAYMENT-RESPONSE` header.

## Protect a non-FastAPI ASGI app

The core middleware is the advanced path for Starlette-only applications and
custom ASGI stacks. Build one offer per route and filter paths yourself:

```python
from starlette.applications import Starlette
from starlette.middleware import Middleware
from starlette.middleware.base import BaseHTTPMiddleware
from x402_sdk import build_payment_required, require_payment

OFFERS = {"/premium": build_payment_required(payments, price="0.05")}


async def dispatch(request, call_next):
    offer = OFFERS.get(request.url.path)
    if offer is None:
        return await call_next(request)
    return await require_payment(payments, offer)(request, call_next)


app = Starlette(routes=[...], middleware=[Middleware(BaseHTTPMiddleware, dispatch=dispatch)])
```

The middleware has no replay store and creates an `httpx.AsyncClient` per
request unless you pass a shared client. Prefer the FastAPI facade for new
applications; use `require_payment` when you cannot adopt it.

## Next steps

- [FastAPI integration](fastapi.md) — dynamic prices, routers, discovery,
  hooks, replay protection, error mapping.
- [SDK reference](sdk-reference.md) — config fields, builders, client methods.
- [Testing](testing.md) — mock the facilitator and assert verify/settle order.
- [Behavior and caveats](behavior.md) — read before going to production.
