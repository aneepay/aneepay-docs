---
title: Telegram notifications
description: Payment status and webhook failure notifications delivered by the AneePay Telegram bot, including outbox delivery guarantees, message formats, and admin alerts.
---

# Telegram notifications

The bot delivers two kinds of push notifications to a connected owner:

| Notification kind | Trigger | Recipient |
| --- | --- | --- |
| `payment_status` | Payment status changes from `pending` to `success` or `failed` | Profile owner's Telegram account |
| `webhook_failed` | A webhook delivery reaches the terminal `failed` state after all retries | Profile owner's Telegram account and the admin chat alert |

Notifications are stored in a durable Django outbox (`TelegramNotification`),
not sent directly from the payment listener. The bot pulls them, sends them
through Telegram, and acknowledges them afterwards.

## Payment status notifications

A `payment_status` notification is enqueued when a `PaymentInfo` record is
saved and its previous status was `pending` while the new status is `success`
or `failed`. Newly created payment records and non-terminal statuses do not
produce notifications.

The notification is created only if the account owner has an **active**
Telegram binding at that moment. If there is no active binding, the event is
logged (`telegram.notification.skipped_no_binding`) and nothing is enqueued.

The payload carries:

| Field | Meaning |
| --- | --- |
| `payment_id` | Payment UUID |
| `status` | Terminal payment status |
| `amount` | Payment amount from `payment_details.amount` or the payment record |
| `token` | Token symbol, if present |
| `network` | Network name, defaulting to `amoy` for sandbox and `polygon` otherwise |
| `description` | Payment description, if present |
| `is_sandbox` | Sandbox flag |
| `confirmed` | Whether the payment is confirmed |
| `domain` | Account domain, empty for accounts without a domain |

The delivered message uses the same layout as the `/status` card:

```text
✅ Payment succeeded
Amount: 19.50 USDT · Polygon
Payment: 550e8400-e29b-41d4-a716-446655440000
Confirmed: yes
Description: Order #123
```

Sandbox payments include the warning line:

```text
⚠️ Test mode — do not deliver real goods.
```

Status headers, amount formatting, and the sandbox warning are documented in
[Commands and payment cards](commands.md#status-card).

## Webhook failure notifications

A `webhook_failed` notification is enqueued when a `WebhookDelivery` record
reaches the terminal `failed` state (after the configured retry attempts —
see [Delivery, retries, idempotency](../webhooks/delivery-retries-idempotency.md)).
The event also requires an active Telegram binding at that moment.

The payload carries:

| Field | Meaning |
| --- | --- |
| `payment_id` | Payment UUID |
| `domain` | Account domain, or empty |
| `attempts` | Number of delivery attempts made |
| `response_status` | Last HTTP status returned by the merchant endpoint, if any |
| `last_error` | Last error text, truncated to 200 characters |

Message formats:

=== "Account with a domain"

    ```text
    ⚠️ Webhook delivery failed for payment 550e8400-e29b-41d4-a716-446655440000 (example.com) after 8 attempts
    ```

=== "Account without a domain"

    ```text
    ⚠️ Webhook delivery failed for payment 550e8400-e29b-41d4-a716-446655440000 after 8 attempts
    ```

The same text is also sent to the admin chat as an alert prefixed with
`[alert]` and a space; see [Admin alerts](#admin-alerts).

## Deduplication

Each notification has a unique `dedup_key`:

| Kind | `dedup_key` |
| --- | --- |
| `payment_status` | `payment_status:<payment_id>` |
| `webhook_failed` | `webhook_failed:<payment_id>` |

The outbox uses `get_or_create` on `dedup_key`. Repeated saves, signal
re-delivery, or webhook replays never create a second notification for the same
event. Duplicate creation attempts are logged as
`telegram.notification.duplicate`.

## Delivery loop

The bot starts a background notification task alongside the Telegram update
handler. Every cycle (`NOTIFICATIONS_POLL_INTERVAL`, default 5 seconds):

1. Pull a batch from Django:
   `GET /internal/telegram/notifications/?after=<cursor>&limit=<batch>`.
   The batch size is `NOTIFICATIONS_BATCH_SIZE` (default 50); the server caps
   the limit at 100.
2. Django returns unacknowledged notifications with `id` greater than `after`,
   ordered by `id`. Each item includes `telegram_user_id` — the active binding
   recipient for the owner at pull time, or `null` when no active binding
   exists.
3. For each item in order:
   - if it is `webhook_failed`, send the admin alert first (deduplicated);
   - if `telegram_user_id` is `null`, log
     `notification_skipped_no_binding` and mark the item as handled without
     sending;
   - otherwise format the message and send it to the owner's Telegram chat.
4. Acknowledge all handled IDs with
   `POST /internal/telegram/notifications/ack/`.
5. Advance the in-memory cursor to the last handled notification ID.

If Django is unreachable, the bot logs `notifications_pull_failed` and retries
on the next cycle. An unexpected exception inside a cycle is logged
(`notifications_cycle_failed`) and does not stop the loop.

### Rate limiting and retries

| Condition | Bot behaviour |
| --- | --- |
| Normal sending | Throttled to at most 20 messages per second between sends |
| Telegram returns `TelegramRetryAfter` | Sleeps for the retry-after period and retries the same message |
| Telegram returns another API error | Stops the current batch; the failed item and everything after it remain unacknowledged and are retried on the next cycle |
| Telegram returns `TelegramForbiddenError` (the user blocked the bot) | Calls `POST /internal/telegram/binding/deactivate/` with reason `bot_blocked`, remembers the item as handled, and continues |
| Acknowledgement request fails | The cursor is not advanced; the same unacknowledged items are returned next cycle |

### Delivery guarantees

| Property | Behaviour |
| --- | --- |
| Delivery model | At-least-once — a notification can be sent again if the bot crashes or fails to acknowledge |
| Cursor storage | In memory (`cursor` starts at `0` on every bot start) |
| Deduplication of re-sent items | In-memory LRU cache of the last 200 delivered notification IDs per process |
| Ordering | Items are processed in ascending notification ID order; a transient failure pauses the batch |
| Single instance | Delivery state is process-local; run exactly one bot instance to avoid duplicate sends |
| Binding changes | Recipient is resolved when the bot pulls the batch; if the binding is already inactive, the item is skipped and acknowledged |

Because the cursor resets after a restart, the bot pulls from the beginning of
the unacknowledged outbox. Already acknowledged records are filtered out by
Django (`acknowledged_at` set), so a restart does not resend them. Items that
were sent but not acknowledged can be delivered again — this is the intended
at-least-once trade-off.

### Blocked bot handling

When a user blocks the bot, Telegram rejects `sendMessage` with
`TelegramForbiddenError`. The bot deactivates the binding with reason
`bot_blocked` and acknowledges the notification so the queue does not stall.
Future notifications for that profile are not enqueued until the user connects
Telegram again.

## Admin alerts

The admin chat receives two kinds of `[alert]` messages:

1. **Terminal webhook failure** — sent by the notification delivery loop for
   each `webhook_failed` notification, even when no owner recipient is
   available. The alert text is the same webhook failure message prefixed with
   `[alert]` and a space.
2. **Unhandled update error** — sent by the global error handler for exceptions
   raised while processing a Telegram update. The alert includes the update
   ID, chat ID, exception type, message, and a traceback truncated to 1,500
   characters. The key is `unhandled_error:<ExceptionType>`.

Alerts are deduplicated by key for 300 seconds (`AlertService`):

- The first event for a key is sent immediately.
- Events for the same key within the window are suppressed and counted.
- The next unsuppressed alert for that key includes `(suppressed: N)` after a
  space with the number of suppressed events.

Alert delivery failures are logged (`alert_delivery_failed`,
`webhook_failed_alert_delivery_failed`) and not retried. The admin chat ID is
the same `ADMIN_CHAT_ID` used for support — see
[Admin chat and moderation](admin-moderation.md).

## Related pages

- [Connect Telegram](connect-telegram.md) — why notifications require an active
  binding.
- [Architecture and internal API](architecture.md#data-model) — outbox model
  and internal endpoints used by the delivery loop.
- [Webhooks](../webhooks/overview.md) — the webhook lifecycle that can produce
  a terminal failure.
- [Troubleshooting](troubleshooting.md#notifications) — missing or duplicate
  notifications.
