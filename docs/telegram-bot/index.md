---
title: Telegram bot
description: Use the AneePay Telegram bot to connect your account, check payments, receive status notifications, and contact support from Telegram.
---

# Telegram bot

The AneePay Telegram bot is the official Telegram companion for merchants and
support. It does two jobs:

1. **Merchant assistant** — connects your Telegram account to your AneePay
   profile so you can check payments with `/status` and `/payments` and receive
   push notifications about payment status and failed webhooks.
2. **Support relay** — forwards messages from users in private chat to the
   AneePay support chat and lets support reply directly to the user.

The bot does not hold funds, create payments, or change account settings. It
reads payment data from the AneePay API and stores only the minimum binding
data in AneePay.

## Capabilities

| Capability | Where it runs | Details |
| --- | --- | --- |
| Connect a Telegram account | Dashboard + bot | One-time token, 10-minute TTL, `/start <token>` |
| Disconnect a Telegram account | Dashboard + bot | **Disconnect** button or `/unlink` |
| Check one payment | Bot command | `/status <payment-id>` |
| List recent payments | Bot command + inline filters | `/payments`, filters `Status` and `Period` |
| Receive payment notifications | Background delivery loop | Payment succeeded or failed |
| Receive webhook failure notifications | Background delivery loop | Sent after a terminal webhook failure |
| Contact support | Private chat | Text and media forwarded to the support chat |
| Reply to users | Support chat | Reply to the forwarded `#id…` message |
| Moderate users | Support chat | `/ban`, `/shadowban`, `/unban`, `/list_banned` |

## How it fits together

```mermaid
flowchart LR
    U[Telegram user] -->|messages, commands| B[Telegram bot<br/>aneepay-bot]
    A[Support admin] -->|replies, admin commands| B

    subgraph AneePay
        D[Django<br/>/internal/telegram/*]
        F[FastAPI<br/>payments read endpoints]
        DB[(PostgreSQL)]
    end

    B -->|binding, notifications| D
    B -->|payment status and lists| F
    D --> DB
    F --> DB

    L[Payment listener] -->|PaymentInfo status change| D
    W[Webhook outbox] -->|terminal delivery failure| D
    D -->|unread notifications| B
    B -->|push messages| U
```

The bot is an aiogram 3 service in the `telegram/` directory of the monorepo.
Django owns the binding records and the notification outbox; the bot keeps
short-lived caches in memory and never connects to PostgreSQL directly.

## In this section

- [Connect Telegram](connect-telegram.md) — link and unlink a Telegram account,
  token rules, and binding behaviour.
- [Commands and payment cards](commands.md) — `/status`, `/payments`, filters,
  payment card fields, and message formats.
- [Notifications](notifications.md) — payment status and webhook failure
  notifications, delivery guarantees, and admin alerts.
- [Support chat](support-chat.md) — user-to-support forwarding, admin replies,
  limits, and unsupported message types.
- [Admin chat and moderation](admin-moderation.md) — `/who`, bans, shadow bans,
  and admin alerts.
- [Configuration and deployment](configuration.md) — environment variables,
  polling and webhook modes, Docker, health checks, and CI.
- [Architecture and internal API](architecture.md) — data model, internal
  endpoints, FastAPI integration, and invariants.
- [Troubleshooting](troubleshooting.md) — symptoms, causes, and fixes.

## What the bot does not do

| Not available | Instead |
| --- | --- |
| Create, cancel, or refund payments | Use the [API](../payments/create-payment.md) or the [dashboard](../dashboard/overview.md) |
| Edit accounts, API keys, or wallets | Use the [dashboard](../dashboard/overview.md) |
| Store chat history or attachments | Support messages are forwarded through Telegram, not archived in AneePay |
| Persist ban lists | Ban lists live in memory and reset on bot restart |
| Per-account notification preferences | Every active binding receives events for all accounts of its owner |
| Work in groups, channels, or topics | The support and merchant flows are designed for private chats and the configured admin chat |

## Related sections

- [Dashboard overview](../dashboard/overview.md) — the **Telegram notifications**
  card is on the accounts page.
- [Accounts](../dashboard/accounts.md) — dashboard account management and the
  `telegram` account channel, which is a sales channel separate from this bot.
- [Webhooks](../webhooks/overview.md) — when a terminal webhook failure occurs.
- [Troubleshooting](../troubleshooting.md) — general platform troubleshooting.
