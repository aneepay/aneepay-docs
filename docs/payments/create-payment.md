---
title: Create a payment
description: Create a payment with POST /payments/, pass amount, token, and network, then use the returned checkout_url to accept crypto from your customer.
---

# Create a payment

`POST /payments/` creates a payment and returns a hosted `checkout_url`.
Calls are **server-to-server only** and authenticated with an API key sent as
`Authorization: Bearer ak_...`, which must never reach the browser. Create the
key on the account page ([API keys](../dashboard/api-keys.md)).

**Base URL:** `https://api.aneepay.com` (unversioned).

## Request

| Header | Required | Description |
| --- | --- | --- |
| `Authorization` | **Yes** | `Bearer ak_<prefix>_<secret>`: an API key with the `payments:write` scope. |
| `Content-Type` | **Yes** | `application/json`. |
| `Origin` | No | Secondary check for **web** accounts: if present, must match the account's `domain`, otherwise **403**. Skipped for `telegram`/`offline` accounts, which have no domain. |

| Query parameter | Type | Description |
| --- | --- | --- |
| `sandbox` | `string` | Pass `yes` to create a testnet payment (Amoy, test USDC, `is_safe` bypassed). See [Sandbox](../sandbox.md). |

### Body

| Field | Type | Required | Rules | Example |
| --- | --- | --- | --- | --- |
| `amount` | decimal | **Yes** | `> 0`; rounded to **2 decimal places** (`ROUND_HALF_UP`, for example `0.005` → `0.01`). | `19.50` |
| `token` | string | **Yes** | `usdt` \| `usdc` \| `dai` (case-insensitive). | `usdt` |
| `network` | string | **Yes** | `polygon` (mainnet) \| `amoy` (testnet); case-insensitive. | `polygon` |
| `description` | string | No | Max **500** characters. **Public** — shown to the customer and readable through the public status endpoint; use an order number, never personal data. | `Order #12345` |

Unknown fields return **422** — a typo such as `"amt"` is rejected, not silently
ignored.

## Response

```json title="response.json"
{
  "id": "3f8a1c2e-9b4d-4e6f-8a1c-2e9b4d4e6f8a",
  "operation_id": 84458472300955518321153401751165890442,
  "status": "pending",
  "checkout_url": "https://aneepay.com/payment/3f8a1c2e-9b4d-4e6f-8a1c-2e9b4d4e6f8a/"
}
```

| Field | Meaning |
| --- | --- |
| `id` | Payment UUID (your order reference on the AneePay side). |
| `operation_id` | The same payment encoded as `uint128` (`int(id)`), for the smart contract. Lossless and bijective: `uuid.UUID(int=operation_id)` restores `id`. This is what appears on-chain and in webhooks — store it on your order. |
| `status` | Always `pending` at creation. |
| `checkout_url` | Hosted checkout page — redirect the customer here. Format: `https://aneepay.com/payment/{uuid}/`. |

The response is JSON, not HTML: your backend receives it and redirects the
customer itself.

## Examples

=== "curl"

    ```bash title="Terminal"
    curl -X POST "https://api.aneepay.com/payments/" \
      -H "Authorization: Bearer $ANEEPAY_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{"amount": "19.50", "token": "usdt", "network": "polygon", "description": "Order #12345"}'
    ```

=== "Python"

    ```python title="create_payment.py" linenums="1"
    import os

    import requests

    api_key = os.environ["ANEEPAY_API_KEY"]

    resp = requests.post(
        "https://api.aneepay.com/payments/",
        headers={"Authorization": f"Bearer {api_key}"},
        json={
            "amount": "19.50",
            "token": "usdt",
            "network": "polygon",
            "description": "Order #12345",
        },
        timeout=15,
    )
    resp.raise_for_status()
    payment = resp.json()  # id, operation_id, status, checkout_url
    ```

=== "JavaScript"

    ```javascript title="create-payment.js" linenums="1"
    const res = await fetch("https://api.aneepay.com/payments/", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${process.env.ANEEPAY_API_KEY}`,
      },
      body: JSON.stringify({
        amount: "19.50",
        token: "usdt",
        network: "polygon",
        description: "Order #12345",
      }),
    });
    if (!res.ok) throw new Error(`AneePay error ${res.status}`);
    const payment = await res.json();
    ```

=== "PHP"

    ```php title="create_payment.php" linenums="1"
    <?php
    $apiKey = getenv('ANEEPAY_API_KEY');
    $resp = file_get_contents('https://api.aneepay.com/payments/', false, stream_context_create([
        'http' => [
            'method' => 'POST',
            'header' => "Content-Type: application/json\r\nAuthorization: Bearer $apiKey\r\n",
            'content' => json_encode([
                'amount' => '19.50',
                'token' => 'usdt',
                'network' => 'polygon',
                'description' => 'Order #12345',
            ]),
        ],
    ]));
    $payment = json_decode($resp, true);
    ```

## Errors

Errors use RFC 7807 (`application/problem+json`) with a `code` field —
see [Errors](../errors/index.md).

| Status | `code` | When |
| --- | --- | --- |
| `401` | `invalid_api_key` | The `Authorization` header is missing, not `Bearer ak_...`, or the key is unknown, malformed, or revoked. |
| `403` | `ip_not_allowed` | The request comes from an IP outside the key's allowlist. |
| `403` | `scope_denied` | The key does not carry the `payments:write` scope. |
| `403` | `account_not_safe` | The account's domain is flagged `is_safe: false` (web accounts only, production). |
| `403` | `domain_mismatch` | The request carries an `Origin` header that does not match the account's domain (web accounts only). |
| `422` | `validation_error` | Body fails validation (bad `amount`/`token`/`network`, extra fields, `description` > 500). |
| `500` | `internal_error` | Server-side failure during payment initialization. |

!!! note "401 does not reveal why the key failed"
    A missing, malformed, unknown, and revoked key all return the same
    **401 `invalid_api_key`**, so the response does not tell an attacker whether
    a key prefix exists.

## After creation

1. Save `id` and `operation_id` on your order.
2. Redirect the customer to `checkout_url`
   ([hosted checkout](checkout-and-dapp.md)).
3. Track the outcome with [webhooks](../webhooks/overview.md) or
   [polling](status-and-polling.md).

Retries: there is **no idempotency key** — every call creates a new payment.
See [Idempotency and retries](idempotency-and-retries.md).

## Related sections

- [Split and batch payments](split-payments.md) — prepared `POST /payments/split/` and `/payments/batch/`.
- [Payment links](payment-links.md) — reusable links that prepare payments.
- [Amounts, rounding, and limits](amounts-rounding-and-limits.md) — precision and fee rounding.
- [Networks, tokens, and fees](networks-tokens-fees.md) — token addresses and gas rules.
- [Hosted checkout and dApp](checkout-and-dapp.md) — what the customer sees.
