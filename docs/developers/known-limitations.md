---
title: Known limitations
description: Review what AneePay does not do today, feature-scope limits to consider before building, and current platform constraints.
---

# Known limitations

What AneePay does not do today. Knowing this before you design an integration
saves time. Everything here describes the current public surface — nothing on
this page is a commitment that any of it will change.

## Not implemented

| Capability | Status | Where to look instead |
| --- | --- | --- |
| Refunds (full or partial) | Not implemented — settlement is final and AneePay has no access to the merchant wallet | [Refunds and non-features](../payments/refunds-cancellations-and-non-features.md) |
| Geo-blocking | Not provided — AneePay does not block customers by country, region, or IP; enforce restrictions on your side | [Geo-blocking](../payments/geoblocking.md) |
| Customer cancellation | Not implemented — a pending payment only confirms or fails | [Payment lifecycle](../getting-started/payment-lifecycle.md) |
| Subscriptions and recurring payments | Not implemented — no stored authorizations | [Refunds and non-features](../payments/refunds-cancellations-and-non-features.md) |
| In-store (point-of-sale) payments | Not implemented — acceptance is online only | [Product overview](../getting-started/overview.md) |
| MCP transport for x402 | Not implemented — HTTP transport only in this release | [x402 known limitations](../x402/behavior.md#known-limitations) |
| Fiat rails (cards, bank transfers) | Not implemented — stablecoins on Polygon only | [Networks, tokens, and fees](../payments/networks-tokens-fees.md) |

## Feature-scope limits

| Area | Limit |
| --- | --- |
| Payment links | Fixed parameters after creation; create a new link to change them |
| Split and batch payments | No gasless path; the customer's wallet sends the transaction and pays gas in POL |
| Shopware and Bitrix plugins | Not published — use the [custom integration recipe](../cms/custom-integration.md) |
| WooCommerce block-based checkout | Classic checkout (shortcode) only — see [CMS troubleshooting](../cms/troubleshooting.md) |
| x402 networks and tokens | Production `eip155:137` with USDC only; one accepted offer per route |
| x402 wire version | v2 only — v1 requests are rejected with `invalid_x402_version` |
| Supported CMS platforms | WooCommerce, OpenCart, PrestaShop only — see [CMS overview](../cms/index.md) |
| API versioning | No version segment in URLs; changes are tracked in the [API changelog](../api/changelog.md) |
| Refund or reversal path in the x402 SDK | None — handlers must be idempotent because settlement starts as soon as a handler returns a success status |

## Before you build

- [Refunds and non-features](../payments/refunds-cancellations-and-non-features.md)
- [x402 known limitations](../x402/behavior.md#known-limitations)
- [Product changelog](../changelog.md)

## Related sections

- [Contracts](contracts/index.md) · [Security for developers](security.md)
- [FAQ](../faq.md) · [Troubleshooting](../troubleshooting.md)
