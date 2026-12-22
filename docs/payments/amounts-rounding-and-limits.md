---
title: Amounts, rounding, and limits
description: See how AneePay handles amount precision and rounding at the API, storage, and contract layers, plus description and other request limits.
---

# Amounts, rounding, and limits

The API request, the stored payment, and the smart contract each apply explicit
rounding rules.

## At the API layer

- `amount` must be a decimal **greater than zero**. It may be sent as a JSON
  number or a numeric string; prefer a string to avoid floating-point rounding
  in your own code.
- It is **rounded to 2 decimal places** with `ROUND_HALF_UP` (round half up:
  `0.005` → `0.01`) as soon as the request is validated.
- Values are serialized back as strings with at least two fraction digits and
  no unnecessary trailing zeros (`19.50`, `10.00`).
- No explicit maximum amount is enforced by the schema.

```python title="Rounding" linenums="1"
from decimal import Decimal, ROUND_HALF_UP

def round_amount(value: Decimal) -> Decimal:
    return value.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

assert round_amount(Decimal("19.5")) == Decimal("19.50")
assert round_amount(Decimal("0.005")) == Decimal("0.01")
assert round_amount(Decimal("1.234")) == Decimal("1.23")
```

## Stored precision

- AneePay stores amounts with up to **6 decimal places**, but a standard
  `POST /payments/` amount is still subject to the 2-decimal rounding described
  above. The extra stored precision matters for machine-payment paths such as
  [x402](../x402/index.md), where sub-cent amounts are settled directly and do
  not pass through the checkout rounding.
- `amount` in API responses is re-formatted: at least two fraction digits,
  trailing zeros stripped (`19.500000` → `19.50`, `10` → `10.00`).
- `fee` and `net_amount` are on-chain arithmetic and keep **6 decimal places**:
  a `19.50` USDT payment returns `"fee": "0.097500"` and
  `"net_amount": "19.402500"`. Do not parse them as 2-decimal values, and do not
  compare them with `amount` as strings.

## On-chain (the contract)

The contract works in **base units** — integer token units after multiplying
by `10^decimals` (USDT/USDC: 6, DAI: 18). The 0.5% fee uses integer
arithmetic:

```text
feeAmount = amountWei × 50 / 10000      # integer division, rounds down
netAmount = amountWei − feeAmount
```

Consequences:

- The fee is **floored**: dust below the smallest base unit of the fee is
  never charged (for 6-decimal tokens, amounts below `0.0002` produce a zero
  fee). This is expected contract behavior, not a bug.
- In **split and batch** payments, fee and per-recipient net amounts use
  integer arithmetic; any division remainder is given to the **last
  recipient**, so no dust accumulates on the contract. Split gross amounts are
  calculated from basis points the same way before `PolygonBatchPayment.pay`
  is prepared.
- `amount == 0` reverts (`InvalidAmount`); the API rejects it earlier with
  422 anyway.

## `description` limits

- Optional, default empty.
- Maximum **500** characters for standard payments; **255** characters for
  split, batch, and payment-link requests. Longer values are rejected with 422.
- The text is **public** (checkout page, public status endpoint) — put an
  order number or short item name there, never personal data. See
  [Security and privacy](security-and-privacy.md).

## Other limits

| Limit | Value | Where enforced |
| --- | --- | --- |
| `amount > 0` | required | API (422) and contract (revert) |
| Split and batch recipients | 1..100 | API (422) and contract (`MAX_RECIPIENTS`) |
| Split shares | 1..10000 each, sum = 10000 | API (422) |
| Split and batch amounts | At most token decimals; extra precision rejected | API (`invalid_amount_precision`) |
| `token` | `usdt`\|`usdc`\|`dai` | API pattern (422) |
| `network` | `polygon`\|`amoy` | API pattern (422) |
| CSV export rows | ≤ 10 000 per file | Dashboard ([export](reconciliation.md)) |

## Practical guidance

- Keep amounts in decimal types on your side; never convert to binary floats.
- Compare amounts as strings or decimals in reconciliation code — the list
  endpoint returns `amount` as a string.
- For machine-scale micro-payments, prefer the [x402](../x402/index.md) flow,
  which is built for sub-cent amounts.

## Related

- [Networks, tokens, and fees](networks-tokens-fees.md) — addresses and decimals.
- [Create a payment](create-payment.md) — request schema.
