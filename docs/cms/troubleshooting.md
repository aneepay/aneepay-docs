---
title: CMS plugin troubleshooting
description: Resolve common WooCommerce, OpenCart, and PrestaShop plugin problems by symptom, covering installation, checkout, order statuses, webhooks, and logs.
---

# CMS plugin troubleshooting

Symptom → cause → fix for the three official plugins. Platform-agnostic problems
(API errors, webhooks, reconciliation) are covered in the general
[Troubleshooting](../troubleshooting.md) page; this page only lists what is
specific to the plugins.

!!! warning "Beta"

    The plugins are in beta. Check [Beta limitations](limitations-beta.md) for
    the known gaps before filing a bug.

## Installation and settings

| Symptom                                            | Likely cause                                                                                                    | Fix                                                                                                                          |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Payment method not listed after install            | WooCommerce inactive (WC plugin), payment extension not installed (OpenCart), module not installed (PrestaShop) | Activate WooCommerce; run **Extensions → Payments → AneePay → Install**; install the module with **Upload a module**          |
| Settings do not save                             | Account ID is not a UUID, the API key is empty or malformed, or Webhook Secret is empty                         | Enter the account UUID exactly and a key in `ak_<prefix>_<secret>` form; the secret must be non-empty at least once (a blank field on re-save keeps the stored value) |
| "AneePay Account ID is not configured" at checkout | Account ID field empty                                                                                          | Fill it in on the gateway settings page                                                                                      |
| `401 invalid_api_key`                              | API key is missing, malformed, unknown, or revoked                                                              | Paste a key from **Accounts → account → API Keys**; the header is `Authorization: Bearer ak_…`                               |
| `403 account_id_mismatch`                          | The API key belongs to a different account than the UUID in the request                                         | Use a key created for the same account whose UUID the plugin stores                                                          |
| `403 scope_denied`                                 | The key lacks `payments:read` (payment list) or `payments:write` (create a payment)                             | Edit the key scopes in the dashboard, or create a key with the scopes the plugin needs                                       |
| `403 ip_not_allowed`                               | The store's egress IP is outside the key's IP allowlist                                                         | Add the store IP or CIDR range to the key, or clear the allowlist                                                            |
| `403 domain_mismatch`                              | `Origin` host differs from the account `domain` (often `www` vs bare domain, or http vs https host mismatch)    | Make the Domain setting and the account domain identical                                                                     |
| `403 account_not_safe`                             | Domain still flagged by the reputation check                                                                    | Wait for the review, contact support, or enable Test mode (sandbox bypasses the check)                                       |
| Test connection fails but the API works from curl  | Missing or incorrect Domain setting, or the key belongs to another account or environment                       | Fix the Domain setting; confirm that the key and the account UUID belong to the same account ([API keys](../dashboard/api-keys.md)) |

!!! note "Create keys once per integration"

    A key is shown once, immediately after creation. AneePay stores an
    8-character prefix and an Argon2id hash, so a lost key cannot be recovered.
    To rotate, create a new key with the same scopes, paste it into the plugin,
    then revoke the old one — see [API keys](../dashboard/api-keys.md).

## Checkout

| Symptom                                                          | Likely cause                                                   | Fix                                                                                                                                              |
| ---------------------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| AneePay missing from checkout (WooCommerce)                      | Block-based Cart/Checkout page                                 | Use the classic checkout shortcode — blocks integration is not implemented                                                                       |
| Customer sent back to checkout with an error                     | API rejected the payment (validation, `is_safe`, connectivity) | Read the message; check the API key, sandbox state, and the request log on the settings page                                                     |
| Two payments for one order                                       | — (should not happen)                                          | The plugins reuse a pending payment for the same order; if you see duplicates, note both payment IDs and contact support with `operation_id`s    |
| Token amount differs from the order total                        | Shop currency is not USD; rate source; deliberate round-up     | Expected: shop total → USD → token, rounded **up** to 2 decimals; check the conversion breakdown on the payment card and the rate source setting |
| Sandbox payment charged in USDC although USDT is configured      | Sandbox forces USDC                                            | Expected behavior; disable Test mode for live payments ([Sandbox](../sandbox.md))                                                                |
| Customer's redirect lands on the result page with no order shown | The signed cookie that carries the order is missing (another browser, cleared cookies, or more than 24 hours later) | The page has no order to look up, so it shows the pending state without order details; the order itself is still updated by the webhook or the cron job. Find it in the admin by the payment ID |

## Order statuses

| Symptom                                                        | Likely cause                                                                                                         | Fix                                                                                                                                       |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Order stays `pending` although the payment succeeded           | Webhook never arrived (`status_url` not set in the account panel, wrong URL, or store unreachable from the internet) | Set `status_url` from the plugin settings page; meanwhile the sync/cron fallback confirms the order ([Webhooks](../webhooks/overview.md)) |
| OpenCart: `failed` / `cancelled` never change the order status | The status was saved as empty, or all four statuses point to the same one                                                  | Defaults are pending 1 / paid 2 / failed 10 / cancelled 7; saving an empty or duplicated status is rejected, so re-save the mapping page |
| Order was downgraded after being paid                          | — (should not happen)                                                                                                | `success` is terminal in all plugins; a downgrade indicates a manual status change — restore it and report with the payment ID            |
| Stock not released after a failed payment                      | Order never entered a stock-reserving status, or restoration already ran                                             | A one-time marker on the order prevents a double restock; release manually if the order was created outside the plugin flow               |
| Order note/history missing the operation ID                    | Payload had no `operation_id`                                                                                        | Use the payment ID stored on the order / in the mapping table for support                                                                 |

## Webhooks

| Symptom                                     | Likely cause                                                                                    | Fix                                                                                          |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Webhook receiver answers `401`              | Webhook Secret in the plugin differs from the account's secret (or is empty)                    | Copy the secret from the AneePay panel into the plugin; the plugins verify **fail-closed**   |
| Webhook rejected with `400`                  | Body is not JSON, `status` is outside the whitelist, or `version`/`event_id` came with a `timestamp` that is missing, non-numeric or negative | The signature is the only authorisation — `timestamp` is informational; check the body the sender posted |
| Webhook returns `404`                       | No order matches the payload (payment created by another integration, or mapping table missing) | Check the stored mapping (order metadata) and the payment ID                                 |
| Webhooks arrive but nothing changes         | Status not in the whitelist, or status already applied                                          | Only `pending`/`success`/`failed`/`cancelled` are accepted; duplicates are ignored by design |
| No webhook at all for a test payment        | Sandbox still useful — but `status_url` must still be set                                       | Set `status_url`; sandbox webhooks are delivered with `is_sandbox: true`                     |

!!! note "`failed` and `cancelled` are not sent by the platform"

    A payment created through the API only ever moves `pending → success`, and
    only that transition produces a webhook. `failed` and `cancelled` exist in
    the status enum for records an operator changes manually in the AneePay
    admin — see [Statuses](../reference/statuses-and-codes.md). Order mappings
    for them are harmless, but do not build fulfilment logic that waits for
    them; treat "no `success` webhook yet" as "not paid".

## Status sync

| Symptom                                                      | Likely cause                                               | Fix                                                                                                 |
| ------------------------------------------------------------ | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| WooCommerce orders confirm only when someone visits the shop | WP-Cron runs on traffic                                    | Schedule a server-side cron against `wp-cron.php`, or shorten the Status Sync Interval              |
| OpenCart/PrestaShop cron returns `403`                       | Missing or wrong `secret` query parameter                  | Use the exact cron URL from the settings page (the secret is generated once and shown there)        |
| Cron URL never runs                                          | Not added to the server crontab                            | Add it: `*/5 * * * * curl -s '<cron-url>' >/dev/null` — OpenCart and PrestaShop have no scheduler, so the crontab decides the interval |
| "I already paid" button says forbidden                       | Order opened in another browser/session, or the 24-hour cookie is gone | Retry from the session that started the payment; the check endpoint only accepts the owning session |
| Status check seems stuck                                     | Endpoint rate-limits repeat checks (a few seconds)         | Expected; wait a moment or let the cron/webhook catch up                                            |

## Logs and diagnostics

| Platform     | Where to look                                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| WooCommerce  | **WooCommerce → Status → Logs** (source `aneepay`) after enabling Debug Log; **Request log** panel on the gateway settings page |
| OpenCart     | **Request log** panel on the extension settings page (entries are also persisted)                                               |
| PrestaShop   | **Request log** panel on the module configuration page (entries are also persisted)                                             |

The request log records time, method, endpoint, response code, latency, and a
truncated body — it never contains the Webhook Secret or the API key. Enable
debug logging only while diagnosing, and redact logs before sharing them.

## Before contacting support

<https://t.me/aneepay>

Include:

- platform and version (WooCommerce / OpenCart / PrestaShop + PHP version);
- plugin version (settings page or package name);
- the payment `operation_id` or payment ID;
- a timestamp with timezone, and whether Test mode was on;
- the relevant request-log lines (secrets redacted).

## Related sections

- [General troubleshooting](../troubleshooting.md) — API, webhook, and account errors.
- [Testing your integration](../testing-your-integration.md) — verification checklist.
- [Webhooks overview](../webhooks/overview.md) — delivery contract.
