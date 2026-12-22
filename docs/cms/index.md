---
title: CMS integrations
description: Install and configure official AneePay plugins for WooCommerce, OpenCart, and PrestaShop, and learn the shared plugin flow, settings, and limits.
---

# CMS integrations

AneePay ships ready-made plugins for three e-commerce platforms. A plugin runs the
whole payment lifecycle for you: it creates the payment on the store server,
redirects the customer to hosted checkout, verifies the webhook signature, and
updates the order status — no blockchain code in your store.

!!! warning "Beta"

    The plugins are in beta: the payment flow works end to end, but the admin
    tooling and this documentation are still settling. Read
    [Beta limitations](limitations-beta.md) before taking live payments.

## Supported platforms

| Platform                | Package                              | Guide                                  |
| ----------------------- | ------------------------------------ | -------------------------------------- |
| WooCommerce (WordPress) | `woocommerce-aneepay-<version>.zip` | [WooCommerce](woocommerce.md)          |
| OpenCart 3.x            | `opencart-aneepay-<version>.ocmod.zip` | [OpenCart](opencart.md)             |
| PrestaShop 1.7 / 8      | `prestashop-aneepay-<version>.zip`  | [PrestaShop](prestashop.md)            |

!!! note "Only these three platforms are supported"

    Shopware, Bitrix, Magento, and any other system are **not** covered by a
    dedicated plugin. For them, follow the [custom integration recipe](custom-integration.md)
    — it is exactly the flow the plugins implement, without the platform glue.

| Platform                | Minimum requirements                                     |
| ----------------------- | -------------------------------------------------------- |
| WooCommerce (WordPress) | WordPress 6.0+, WooCommerce 6.0+, PHP 7.4+               |
| OpenCart 3.x            | OpenCart 3.0.x, PHP 7.4+                                 |
| PrestaShop 1.7 / 8      | PrestaShop 1.7.0 or later, PHP 7.4+                      |

Pick the plugin for your platform; there is no generic "one plugin for all"
build. If your platform is not in this table, you implement the same flow
yourself — see [Custom integration](custom-integration.md).

## Common plugin flow

```mermaid
sequenceDiagram
    participant C as Customer
    participant S as Store (plugin)
    participant A as AneePay API
    participant H as Hosted checkout

    C->>S: Selects AneePay at checkout
    S->>A: POST /payments/ (server-side, Bearer API key)
    A-->>S: id, operation_id, checkout_url
    S->>C: Redirect to checkout_url
    C->>H: Pays with wallet (QR / MetaMask)
    H-->>A: On-chain transaction confirmed
    A->>S: Webhook to STATUS_URL (signed)
    S->>S: Verify signature, mark order paid
    H-->>C: Redirect to SUCCESS_URL (or FAIL_URL)
```

1. Create an API key for the account (**Accounts → account → API Keys**) and
   install the plugin. Enter the **Account ID** (UUID), the **API key**, the
   **Webhook Secret**, and the site domain.
2. The plugin settings page shows three store URLs — `STATUS_URL`, `SUCCESS_URL`,
   `FAIL_URL`. Copy them into the AneePay account panel.
3. At checkout the customer picks AneePay. The plugin converts the order total to
   the token amount and calls `POST /payments/` **from the store server**.
4. The customer is sent to the returned `checkout_url` and pays on the hosted
   payment screen.
5. After on-chain confirmation AneePay POSTs a signed webhook to `STATUS_URL`; the
   plugin verifies `X-AneePay-Signature` and marks the order as paid.
6. The customer lands back on `SUCCESS_URL` (or `FAIL_URL`). In parallel the store
   polls the API so a missed webhook cannot strand the order.
7. You reconcile payments with `GET /accounts/{account_id}/payments`.

## What is configurable

All three plugins expose the same core settings:

| Setting              | Purpose                                                                                  |
| -------------------- | ---------------------------------------------------------------------------------------- |
| Account ID           | Account UUID from the dashboard. Identifies the account in `GET /accounts/{account_id}/payments` and in webhooks; it is not a credential. |
| API key              | `ak_<prefix>_<secret>` from the dashboard, sent as `Authorization: Bearer` on every API call. The account is derived from the key. |
| Webhook Secret       | Key for `X-AneePay-Signature` verification. Required — without it webhooks are rejected. |
| Site domain          | Host sent as `Origin`; must match the account `domain`. Defaults to the store host.      |
| Token / network      | `usdt`, `usdc`, or `dai` on `polygon` (live) or `amoy` (test).                           |
| Test (sandbox) mode  | Sends `?sandbox=yes`: Amoy network, USDC, `is_safe` bypass.                              |
| Exchange rate source | Auto rate (Frankfurter/ECB) with a manual fallback, or a manual rate only.               |
| Order status mapping | Which store status means pending, paid, failed, cancelled — OpenCart and PrestaShop only. WooCommerce uses its own statuses and has no mapping to configure. |
| Status sync          | How pending orders are polled when a webhook is missed: WP-Cron in WooCommerce, the cron URL below in OpenCart and PrestaShop. |

!!! note "The account ID and the API key are different values"

    The API key is the credential; the account UUID only identifies the account.
    A plugin needs both: the UUID to read the account payment list, the key to
    authenticate. Keys are shown once, immediately after creation, and stored
    as an 8-character prefix plus a hash. To rotate a key, create a new one with
    the same scopes, deploy it to the store, then revoke the old one — see
    [API keys](../dashboard/api-keys.md).

Platform-specific details and defaults:

- [WooCommerce](woocommerce.md)
- [OpenCart](opencart.md)
- [PrestaShop](prestashop.md)

## Amount conversion

Store currencies are usually not USD. A plugin converts the store total to USD,
then to the token, using a live ECB rate (with store-rate and manual fallbacks)
and rounds the token amount **up** to two decimals, so the merchant never
undercharges. The exact amount the customer pays is shown on the payment
method card at checkout. See
[Amounts and rounding](../payments/amounts-rounding-and-limits.md).

## What the plugins do not do

- No refunds, no customer cancellation, no subscriptions or recurring payments —
  see [Refunds and non-features](../payments/refunds-cancellations-and-non-features.md).
- No in-store (POS) payments.
- No x402. Pay-per-request APIs for AI agents are a separate integration — see
  [x402](../x402/index.md).

## Testing a plugin

Every plugin has a **Test mode** toggle. It creates payments on the Amoy testnet
with USDC and bypasses the `is_safe` check, while keeping real confirmations and
real signed webhooks. See [Sandbox](../sandbox.md).

## In this section

- [WooCommerce](woocommerce.md) — install, settings, checkout, order statuses.
- [OpenCart 3.x](opencart.md) — extension install, status mapping, cron.
- [PrestaShop 1.7 / 8](prestashop.md) — module install, order states, cron.
- [Beta limitations](limitations-beta.md) — what the plugins deliberately do not do.
- [Custom integration](custom-integration.md) — the same recipe for any other site.
- [Plugin development](plugin-development.md) — security, packaging, versioning.
- [Troubleshooting](troubleshooting.md) — plugin-specific symptom → fix tables.

## Related sections

- [Account setup](../getting-started/account-setup.md) — the values you paste into a plugin.
- [Webhooks](../webhooks/overview.md) — what the plugin verifies and when.
- [Security best practices](../security/best-practices.md) — merchant checklist.
