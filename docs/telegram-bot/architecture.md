---
title: Architecture and internal API
description: Internal architecture of the AneePay Telegram bot, Django integration endpoints, data model, FastAPI integration, and delivery invariants.
---

# Architecture and internal API

This page describes how the Telegram bot integrates with AneePay services. It
is useful for operators debugging delivery and for developers changing the bot
or the Django integration module.

## Components and boundaries

| Component | Location | Responsibility |
| --- | --- | --- |
| Bot service | `telegram/` (container `aneepay-bot`) | Telegram API integration, command handlers, support relay, notification delivery loop |
| Django integration | `django/telegram/` | Link tokens, bindings, notification outbox, internal endpoints consumed by the bot |
| Django signals | `payment/signals.py` | Enqueue notifications on payment status change and terminal webhook failure |
| Django dashboard views | `dashboard/views.py` | Issue link tokens and deactivate bindings from the dashboard |
| FastAPI | `fastapi/` | Read-only payment details and account payment lists used by bot commands |
| Telegram Bot API | External | Message delivery; can be replaced by a local Bot API via `CUSTOM_BOT_API` |

Data ownership:

- **Django owns all persistent Telegram state**: `TelegramLinkToken`,
  `TelegramBinding`, `TelegramNotification`. The bot has no database driver
  and talks to Django only through `/internal/telegram/*`.
- **FastAPI owns payment reads**. The bot uses `GET /payments/{payment_id}`
  and `GET /accounts/{account_id}/payments` and never mutates payments.
- **The bot owns process-local state only**: binding cache, notification
  cursor, delivered-notification LRU, ban/shadowban sets, alert deduplication
  timestamps. All of it resets on restart.

## Code structure

```text
telegram/src/
├── main.py                  # Startup: settings, bot, dispatcher, polling/webhook, notifications task
├── core/
│   ├── config.py            # Pydantic Settings from environment and .env
│   ├── di.py                # Minimal Depends() dependency resolution middleware
│   ├── logging.py           # structlog configuration (console / JSON)
│   ├── health.py            # GET /health for webhook mode
│   ├── healthcheck.py       # Container healthcheck entrypoint
│   ├── commands_worker.py   # Bot command menu registration
│   └── block_lists.py       # In-memory banned/shadowbanned sets
├── filters/
│   └── supported_media.py   # Supported media content-type filter
├── middlewares/
│   └── binding.py           # Injects binding, refreshes on merchant commands, handles 403
├── handlers/
│   ├── __init__.py          # Router order and dispatcher wiring
│   ├── adapters.py          # aiogram entities to service models
│   ├── binding.py           # /start <token>, /unlink
│   ├── merchants.py         # /status, /payments, payments callbacks
│   ├── message_edit.py      # Edited message warning
│   ├── user_mode.py         # Support forwarding for private chats
│   ├── errors.py            # Global error handler with admin alerts
│   └── admin/               # Admin chat: /who, bans, replies, warnings
├── models/                  # Pydantic models for bindings, payments, notifications
└── services/                # Business logic: support, moderation, bindings, payments, notifications, alerts
```

Routers are included in a fixed priority order:

1. `errors` — unhandled error handler
2. `admin` — admin chat handlers:
   `unsupported_reply` → `bans` → `admin_no_reply` → `admin_mode`
3. `binding` — `/start <token>` and `/unlink`
4. `merchants` — `/status`, `/payments`, `payments:` callbacks
5. `message_edit` — edited message warnings
6. `user_mode` — private-chat support handlers (filtered to chats other than
   `ADMIN_CHAT_ID`)

The binding middleware runs on messages, edited messages, and callback queries.
For messages whose first word starts with `/status` or `/payments`, and for
callbacks starting with `payments:`, it refreshes the binding from Django;
otherwise it uses the cached value. If a handler raises `TelegramForbiddenError`
and a binding exists, the middleware deactivates that binding with reason
`bot_blocked`.

## Data model

The Django `telegram` app owns three models.

### `TelegramLinkToken`

One-time token used by the dashboard to prove ownership when connecting
Telegram.

| Field | Type | Notes |
| --- | --- | --- |
| `token_hash` | `CharField(64)` unique | SHA-256 hex digest of the raw token; raw token is never stored |
| `user` | FK to user | Owner requesting the link |
| `created_at` | datetime | Auto |
| `expires_at` | datetime, indexed | Issue time + 10 minutes |
| `used_at` | datetime, nullable | Set when redeemed or invalidated by a newer token |

`TelegramLinkToken.issue(user)` creates the record and returns the raw token
once. `is_usable` is true only while `used_at` is empty and the token is not
expired.

### `TelegramBinding`

Active binding between a user profile and a Telegram account.

| Field | Type | Notes |
| --- | --- | --- |
| `user` | OneToOne to user | One binding record per profile |
| `telegram_user_id` | `BigIntegerField` unique | One Telegram account per binding |
| `username` | `CharField(64)` | Last Telegram username reported by the bot; may be empty |
| `is_active` | boolean | Active flag used by delivery, accounts lookup, and middleware refresh |
| `last_error` | `CharField(255)` | Deactivation reason or last binding event, e.g. `unlinked`, `bot_blocked`, `rebound` |
| `created_at`, `updated_at` | datetime | Timestamps |

Linking rules are implemented in `TelegramService.link_account` inside a
transaction with row locks:

- An unknown, expired, or used token raises
  `InvalidTelegramLinkTokenError` (`invalid_token`, HTTP 400).
- If the owner already has an active binding to another Telegram account,
  `TelegramAlreadyLinkedError` is raised (`already_linked`, HTTP 409).
- Re-linking the same Telegram user to the same owner reactivates the existing
  binding and refreshes the username.
- Re-linking the same Telegram user to another owner deactivates the previous
  binding first (`last_error = rebound`), then creates the new one.

Deactivation (`unlink`, `deactivate`) sets `is_active = false` and records the
reason in `last_error`.

### `TelegramNotification`

Durable outbox pulled by the bot.

| Field | Type | Notes |
| --- | --- | --- |
| `user` | FK to user | Notification recipient owner |
| `kind` | `CharField(32)` | `payment_status` or `webhook_failed` |
| `payment` | FK to payment, nullable | Related payment |
| `payload` | JSON | Event fields described in [Notifications](notifications.md) |
| `dedup_key` | `CharField(128)` unique, nullable | `payment_status:<payment_id>` or `webhook_failed:<payment_id>` |
| `created_at` | datetime | Auto |
| `acknowledged_at` | datetime, nullable | Set by the bot after delivery |
| `attempts` | small integer | Default `0` |
| `last_error` | text | Default empty |

Index: `(acknowledged_at, id)` — used by the pull query. The admin site exposes
all three models read-only for inspection.

### Notification triggers

- `payment_post_save`: when a non-created `PaymentInfo` transitions from
  `pending` to `success` or `failed`, Django calls
  `enqueue_payment_status(payment)`. The helper checks for an active binding,
  creates the notification with `get_or_create` on `dedup_key`, and skips
  creation if the owner has no active binding.
- `webhook_delivery_post_save`: when a non-created `WebhookDelivery` reaches
  status `failed`, Django calls `enqueue_webhook_failed(delivery)` with the
  same active-binding and deduplication rules.

## Flows

### Connecting a Telegram account

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant W as Dashboard (Django)
    participant T as Telegram bot
    participant D as Django internal API
    participant TG as Telegram

    U->>W: POST /dashboard/telegram/link/
    W->>D: TelegramService.issue_link_token(user_id)
    D-->>W: raw token (only hash stored, TTL 10 min)
    W-->>U: flash message with /start <token>
    U->>TG: send /start <token>
    TG->>T: update
    T->>D: POST /internal/telegram/link/
    alt token valid
        D-->>T: 204, binding active
        T->>TG: "Telegram connected to your AneePay account"
    else token invalid/expired/used
        D-->>T: 400 invalid_token
        T->>TG: "This link is invalid, expired, or already used..."
    else owner already linked to another Telegram
        D-->>T: 409 already_linked
        T->>TG: "This AneePay account is already connected..."
    end
```

### Delivering a payment notification

```mermaid
sequenceDiagram
    autonumber
    participant L as Payment listener
    participant P as PaymentInfo / signals (Django)
    participant N as TelegramNotification outbox
    participant B as Bot delivery loop
    participant D as Django internal API
    participant TG as Telegram

    L->>P: update status pending → success
    P->>N: enqueue_payment_status (active binding required)
    loop every NOTIFICATIONS_POLL_INTERVAL
        B->>D: GET /internal/telegram/notifications/?after=<cursor>&limit=<batch>
        D-->>B: unacknowledged items + active telegram_user_id
        B->>TG: sendMessage(card)
        B->>D: POST /internal/telegram/notifications/ack/ {ids}
        D-->>B: 204
    end
```

## Internal Django endpoints

All endpoints live under `/internal/telegram/` and are CSRF-exempt. Access
control is a bearer token compared in constant time:

```http
Authorization: Bearer <TELEGRAM_INTERNAL_TOKEN>
```

Missing or wrong token returns `401` with
`{"code": "unauthorized", "detail": "Authorization required"}`. If
`TELEGRAM_INTERNAL_TOKEN` is empty, every request is rejected. Requests are
rate-limited to **600 requests per minute per client IP** with rate-limit scope
`telegram_internal`; exceeding it returns
`429 {"code": "rate_limited", "detail": "Too many requests"}`.

Errors use `{"code": "...", "detail": "..."}`.

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/internal/telegram/link/` | Redeem a link token and create or update a binding |
| `POST` | `/internal/telegram/unlink/` | Deactivate a binding by Telegram user ID |
| `POST` | `/internal/telegram/binding/deactivate/` | Deactivate a binding with a reason |
| `GET` | `/internal/telegram/binding/accounts/` | Linked flag and account IDs of the bound profile |
| `GET` | `/internal/telegram/notifications/` | Pull unacknowledged notifications |
| `POST` | `/internal/telegram/notifications/ack/` | Acknowledge delivered notifications |

### `POST /internal/telegram/link/`

Request:

```json
{
  "token": "<raw link token>",
  "telegram_user_id": 123456789,
  "username": "ivan"
}
```

Response `204 No Content` on success. Errors:

| Status | Code | When |
| --- | --- | --- |
| `400` | `invalid_payload` | Body is not a JSON object, `telegram_user_id` is not an integer, or `username` is not a string |
| `400` | `invalid_token` | Token is missing, unknown, expired, or already used |
| `409` | `already_linked` | The owner already has an active binding to another Telegram account |

### `POST /internal/telegram/unlink/`

Request: `{"telegram_user_id": 123456789}`. Always returns `204`; an unknown
Telegram user or inactive binding is a no-op.

### `POST /internal/telegram/binding/deactivate/`

Request: `{"telegram_user_id": 123456789, "reason": "bot_blocked"}`. Records
the reason in `TelegramBinding.last_error` and returns `204`.

### `GET /internal/telegram/binding/accounts/`

Query: `telegram_user_id=<int>`.

Response:

```json
{
  "linked": true,
  "accounts": [
    {"id": "550e8400-e29b-41d4-a716-446655440000", "domain": "example.com"},
    {"id": "3f8a1c2e-9b4d-4e6f-8a1c-2e9b4d4e6f8a", "domain": null}
  ]
}
```

When the Telegram user has no active binding, the response is
`{"linked": false, "accounts": []}`. The bot accepts account entries as either
objects with `id` or plain ID strings; it caches the list of IDs.

### `GET /internal/telegram/notifications/`

Query parameters:

| Parameter | Default | Rules |
| --- | --- | --- |
| `after` | `0` | Must be an integer `>= 0`; returns notifications with `id > after` |
| `limit` | `50` | Must be an integer `>= 1`; the server clamps values above `100` |

Response:

```json
{
  "items": [
    {
      "id": 42,
      "kind": "payment_status",
      "payload": {"payment_id": "...", "status": "success"},
      "created_at": "2026-12-25T10:30:00+00:00",
      "telegram_user_id": 123456789
    }
  ],
  "next_after": 42
}
```

Only notifications with `acknowledged_at IS NULL` are returned, ordered by
`id`. `telegram_user_id` is the recipient of the owner's active binding at pull
time, or `null` if the binding is inactive or missing. `next_after` is the last
returned ID or the incoming `after` value when the page is empty. Invalid query
parameters return `400 {"code": "invalid_query", ...}`.

### `POST /internal/telegram/notifications/ack/`

Request: `{"ids": [42, 43]}`. Marks unacknowledged records in `ids` with the
current timestamp. Returns `204`; unknown or already-acknowledged IDs are
ignored. A non-list or non-integer element returns `400 invalid_payload`.

## FastAPI integration

The bot's `AneepayApiClient` uses `ANEEPAY_API_BASE_URL` and sends
`Authorization: Bearer <TELEGRAM_INTERNAL_TOKEN>`.

| Bot use | FastAPI endpoint | Authentication |
| --- | --- | --- |
| `/status`, payment notification cards | `GET /payments/{payment_id}` | Public endpoint; no API key needed. The bot still sends its bearer header |
| `/payments` | `GET /accounts/{account_id}/payments` | Bearer accepted either as a merchant API key with `payments:read` or as the internal `TELEGRAM_INTERNAL_TOKEN` |

For the internal token, FastAPI resolves the `account_id` from the request path
and grants `payments:read` for that account. The bot is responsible for
checking ownership: it compares the payment's `account_id` (or the requested
account ID) with the account IDs returned by Django for the bound owner.
Otherwise it returns "Payment not found" or rejects the account selection.

Query parameters used by `/payments`:

| Parameter | Bot value |
| --- | --- |
| `page` | `1` |
| `limit` | `10` |
| `status` | Omitted for `any`; otherwise `success`, `failed`, or `pending` |
| `created_from` | UTC ISO-8601 start bound for `today` / `7d` |
| `created_to` | UTC ISO-8601 end bound for `today` / `7d` |

## Invariants and security notes

- **No direct database access** from the bot; all writes to Telegram state go
  through the bearer-protected Django endpoints.
- **Link tokens are hashed**: only SHA-256 digests are stored, and the raw
  token is returned once to the dashboard. Tokens expire after 10 minutes and
  are invalidated on reissue or redemption.
- **Minimal payment access**: payment reads are read-only and scoped to the
  bound owner's accounts by bot-side checks; the internal service token can
  read account payment lists by path account ID, so protect it as a secret and
  share it only with Django, FastAPI, and the bot.
- **Durable outbox with at-least-once delivery**: notifications survive bot
  restarts; acknowledgements are persisted in Django; the in-memory cursor and
  dedup cache are process-local, so run a single bot instance.
- **Binding source of truth is Django**: the bot cache is refreshed on merchant
  commands and cleared when Django reports an inactive binding.
- **Ban lists are volatile**: moderation state is in memory and clears on
  restart; do not rely on it for permanent blocks.
- **Admin chat is the access boundary**: everyone in `ADMIN_CHAT_ID` can reply
  to users and run moderation commands.

## Related pages

- [Configuration and deployment](configuration.md) — settings, Docker, health
  checks, and quality gates.
- [Notifications](notifications.md) — event payloads and delivery semantics.
- [API authentication](../api/authentication.md) — merchant keys and scopes.
- [Security model](../security/security-model.md) — platform trust boundaries.
