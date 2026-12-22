---
title: Changelog
description: Track public changes to the AneePay HTTP API, including new endpoints and fields, behavioral changes, and how to detect updates yourself.
---

# Changelog

Public changes to the AneePay HTTP API: new endpoints and fields, behavioral
changes, deprecations, and removals.

## Baseline

| Date | Change | Notes |
| --- | --- | --- |
| 2026-12-20 | **Added: CSV reports and payment ledger** | `GET /accounts/{account_id}/reports/payments.csv` and `GET /accounts/{account_id}/reports/ledger.csv` export an account's payments and ledger entries with date, token, and status filters. Both require the `reports:read` scope and the key's account must match `account_id`. Ledger rows are recorded atomically when a payment becomes `success` and include `gross`, `fee`, `net`, `tx_hash`, and `chain_id`. See [Reconciliation](../payments/reconciliation.md#csv-reports-in-the-api). |
| 2026-12-19 | **Added: payment links API** | `POST /links`, `GET /links`, `POST /links/{slug}/close`, public `GET /links/{slug}`, and public `POST /links/{slug}/prepare`. Links are immutable, support `standard`, `split`, and `batch` kinds, deadlines up to 30 days, and `one`/`several`/`unlimited` cardinality. Resolver errors use `404 link_not_found`, `410 link_expired`, `410 link_closed`. See [Payment links](../payments/payment-links.md). |
| 2026-12-19 | **Added: prepared batch and split transactions** | `POST /payments/split/` now accepts `shares` in basis points and `amount`; new `POST /payments/batch/` accepts explicit gross amounts. Both return `status: "prepared"` with an unsigned `PolygonBatchPayment.pay` `transaction` and `preview` instead of `checkout_url`. Added `payouts` to split and batch webhooks, `prepared` payment status, and `D` batch payment type. See [Split and batch payments](../payments/split-payments.md). |
| 2026-12-09 | **Security: Bearer API keys replace `X-Account-Id`** | Authenticated calls now require `Authorization: Bearer ak_<prefix>_<secret>` with a key that has the matching scope. A missing, malformed, revoked, or unknown key returns `401 invalid_api_key`; an IP outside the key allowlist or a key without the required scope returns `403 ip_not_allowed` or `403 scope_denied`. The `X-Account-Id` header is no longer accepted. Create, scope, and revoke keys in the dashboard. See [Authentication](authentication.md) and [API keys](../dashboard/api-keys.md). |
| 2026-12-06 | **Added: gasless checkout endpoints** | `GET /gasless/config` and `POST /gasless/settle` settle a standard USDC payment from an EIP-3009 signature; the hosted checkout calls them. USDT, DAI, split and batch payments, and sandbox keep the transaction path. See [Gasless payments](../payments/gasless-payments.md). |
| - | **Baseline: `info.version` `1.0.0`** | The surface documented in this section: standard payment creation, x402 endpoints, RFC 7807 errors, no version segment in URLs. |

Dated entries are added here whenever the documented surface changes.

## What gets listed

| Category | Meaning |
| --- | --- |
| Added | New endpoints, new request parameters, new response fields. |
| Changed | Behavioral changes to existing endpoints: validation, defaults, limits, error codes. |
| Deprecated | Endpoints or fields that still work but are no longer recommended. |
| Removed | Endpoints or fields that no longer work. |
| Security | Changes to authentication, authorization, or signature rules. |

## How to detect changes yourself

1. Read this page — every published change lands here first.
2. Diff the OpenAPI document against your stored copy:

```bash title="Terminal"
curl -o openapi-new.json https://api.aneepay.com/openapi.json
diff openapi.json openapi-new.json
```

The OpenAPI document is the published contract. Comparing your saved copy with
the current `/openapi.json` therefore shows the contract changes that matter.
See [OpenAPI and ReDoc](openapi-and-redoc.md).

## What is not tracked here

- On-chain network/token availability changes (see
  [Networks, tokens, and fees](../payments/networks-tokens-fees.md)).
- Dashboard UI changes (see [Dashboard](../dashboard/overview.md)).
- Webhook payload additions documented in
  [Payload and signature](../webhooks/payload-and-signature.md).

## Related sections

- [Versioning and deprecation](versioning-and-deprecation.md) — the policy behind this changelog.
- [OpenAPI and ReDoc](openapi-and-redoc.md) — the machine-readable contract.
- [Errors](errors.md) — error codes that may appear.
