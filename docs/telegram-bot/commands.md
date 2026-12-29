---
title: Commands and payment cards
description: Reference for the Telegram bot merchant commands /status and /payments, inline filters, account selection, and payment status card formatting.
---

# Commands and payment cards

The bot answers commands in private chat with the merchant account. Merchant
commands read payment data from FastAPI and verify that the payment belongs to
an account owned by the profile bound to your Telegram account.

## Command list

| Command | Purpose | Needs binding |
| --- | --- | --- |
| `/start` | Greeting with a short description of the support bot | No |
| `/start <token>` | Connect this Telegram account to an AneePay profile | No (token itself is checked) |
| `/help` | Help text about contacting support and supported message types | No |
| `/unlink` | Disconnect this Telegram account from its AneePay profile | No |
| `/status <payment-id>` | Show a payment status card | Yes |
| `/payments` | Show the latest payments with inline filters | Yes |

The Telegram command menu for regular users contains only `/help`. The other
commands are handled by the bot but are not advertised in the menu. The admin
chat has its own menu — see [Admin chat and moderation](admin-moderation.md).

## Check one payment: `/status`

```text
/status 550e8400-e29b-41d4-a716-446655440000
```

The argument must be a payment UUID. The bot:

1. Checks that this Telegram account has an active binding.
2. Requests the payment from FastAPI (`GET /payments/{payment-id}`).
3. Verifies that `account_id` of the payment is among the accounts owned by
   the bound profile.
4. Replies with a formatted payment card.

### Status card

Example reply:

```text
✅ Payment succeeded
Amount: 19.50 USDT · Polygon
Payment: 550e8400-e29b-41d4-a716-446655440000
Confirmed: yes
Description: Order #123
```

| Line | Source | Notes |
| --- | --- | --- |
| Header | `status` | See the status mapping below |
| `Amount` | `payment_details.amount`, `token`, `network` | Token is uppercased, network is capitalized; amount has at least two fractional digits with extra zeros removed |
| `Payment` | Payment UUID | Always present |
| `Confirmed` | `is_confirmed` | `yes` or `no` |
| `Description` | `payment_details.description` | Omitted when empty |
| Sandbox warning | `payment_details.is_sandbox` | Added as `⚠️ Test mode — do not deliver real goods.` |

Status headers:

| Payment status | Header |
| --- | --- |
| `success` | `✅ Payment succeeded` |
| `pending`, `prepared` | `⏳ Payment pending` |
| `failed`, `cancelled` | `❌ Payment failed` |
| Any other value | `Payment <status>` |

For x402 payments or records without an amount in `payment_details`, the
amount line is `Amount: —`. Details are documented in
[Status and polling](../payments/status-and-polling.md) and
[Payment lifecycle](../getting-started/payment-lifecycle.md).

### `/status` errors

| Situation | Bot reply |
| --- | --- |
| No active binding | `Payment status is available after you connect your AneePay account. Use the Connect Telegram button in your AneePay dashboard.` |
| Missing or non-UUID argument | `Provide a valid payment ID in UUID format, for example: /status 550e8400-e29b-41d4-a716-446655440000` |
| Unknown payment ID | `Payment not found` |
| Payment belongs to another owner | `Payment not found` |
| FastAPI unreachable or returned an error | `Could not check payment status right now. Please try again later.` |

A payment owned by another profile intentionally returns the same
`Payment not found` text, so the bot does not reveal that the payment exists.

## List payments: `/payments`

```text
/payments
```

The bot reads accounts owned by the bound profile, then requests the first
page of payments for the selected account from FastAPI
(`GET /accounts/{account-id}/payments`).

### Account selection

| Accounts owned by the profile | Behaviour |
| --- | --- |
| None | `No accounts are linked to your Telegram profile.` |
| One | Queries that account immediately |
| More than one | Asks `Choose an account to view payments:` and shows one button per account: `Account <first 8 characters of the UUID>` |

Pressing an account button queries that account with the default filters
`Status: any` and `Period: all`. The selected account is remembered in the
stateless callback payload, so later filter buttons keep querying the same
account.

### Inline filters

After a successful list the bot attaches two rows of buttons:

| Row | Buttons | Meaning |
| --- | --- | --- |
| Status | `Status: any`, `Status: success`, `Status: failed`, `Status: pending` | Filter by payment status; `any` sends no status filter |
| Period | `Period: today`, `Period: 7d`, `Period: all` | Filter by creation date in UTC |

Period bounds are calculated in UTC:

| Period | Range sent as `created_from` / `created_to` |
| --- | --- |
| `today` | Start of the current UTC day through the end of the current UTC day |
| `7d` | Start of the UTC day six days ago through the end of today (seven calendar days inclusive) |
| `all` | No date bounds |

Buttons are stateless callback data (`payments:<status>:<period>` for a
single-account profile, `payments:acc:<account-id>:<status>:<period>` when
more than one account exists). Pressing a filter edits the existing message
text and keyboard in place. If callback data is malformed or uses unknown
filter values, the bot answers the callback with `Invalid payment filter`
without editing the message.

### List output

The list shows at most 10 payments (the first page only; there is no
pagination in the bot):

```text
Payments:
2026-12-25 10:30 UTC · 19.50 USDT · success · 550e8400
2026-12-24 18:02 UTC · 5.00 USDC · pending · 3f8a1c2e
```

Each row has the format:

```text
<YYYY-MM-DD HH:MM UTC> · <amount TOKEN> · <status> · <first 8 characters of payment id>
```

Timestamps are rendered in UTC. Token is uppercased; if the API returns an
empty token, only the amount is shown.

### `/payments` messages

| Situation | Bot reply |
| --- | --- |
| No active binding | `Payments are available after you connect your AneePay account. Use the Connect Telegram button in your AneePay dashboard.` |
| Profile owns no accounts | `No accounts are linked to your Telegram profile.` |
| Selected account is not owned by the profile | `Account not found` |
| No payments match the filters | `No payments for this filter` |
| FastAPI or internal backend unavailable | `Could not load payments right now. Please try again later.` |
| Invalid callback filter | Callback answer `Invalid payment filter` |

## Data access and privacy

- The bot has no direct database access. It reads payment details and lists
  through the FastAPI service and resolves account ownership through the Django
  internal endpoint.
- The binding check happens on every merchant command and inline callback
  through the binding middleware, so revoking a binding in the dashboard stops
  `/status` and `/payments` on the next command.
- Payment descriptions are public fields — see
  [Security and privacy](../payments/security-and-privacy.md) for what not to
  put into `description`.

## Related pages

- [Connect Telegram](connect-telegram.md) — binding and token rules.
- [Notifications](notifications.md) — push messages with the same payment card
  layout.
- [Status and polling](../payments/status-and-polling.md) — the underlying
  public payment endpoint.
