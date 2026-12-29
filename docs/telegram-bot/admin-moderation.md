---
title: Admin chat and moderation
description: Use the AneePay Telegram bot admin chat to look up users, ban and shadowban abusive users, and receive operational alerts.
---

# Admin chat and moderation

The bot has a single support/admin chat identified by `ADMIN_CHAT_ID`. The
default in local examples is `-1003920376231`; in production point it at your
support group or channel ID (group and channel IDs are negative). The bot
checks the chat ID at the router level, so admin handlers run only in this
chat, and support handlers stay out of it.

## Admin commands

The bot registers this command menu for the admin chat at startup:

| Command | Description shown in menu | Requirement |
| --- | --- | --- |
| `/who` | Get user info | Must be a reply to a forwarded user message |
| `/ban` | Ban a user | Must be a reply to a forwarded user message |
| `/shadowban` | Shadowban a user | Must be a reply to a forwarded user message |
| `/unban` | Unban a user | Must be a reply to a forwarded user message |
| `/list_banned` | List banned users | No reply needed |

`/get` is an alias for `/who` and works the same way, but is not registered in
the menu. Command registration failure for the admin chat (for example a wrong
`ADMIN_CHAT_ID`) is logged as `admin_chat_not_found` and does not stop the bot.

### `/who` and `/get`

Reply to a forwarded user message with `/who` to print:

```text
Name: Ivan Petrov
ID: 123456789
Username: @ivan
```

The user ID comes from the trailing `#id<digits>` hashtag on the replied
message. If the hashtag is missing or malformed, the bot replies with
`Could not extract user ID from reply!` or `Invalid user ID for reply!`.

### `/ban`, `/shadowban`, `/unban`

All three commands are reply-based:

| Command | Effect | Response in admin chat |
| --- | --- | --- |
| `/ban` | Adds the user to the banned set; the user receives a notice on their next message and it is not forwarded | `ID <id> has been banned. The user will be notified when trying to send a message.` |
| `/shadowban` | Adds the user to the shadowbanned set; messages are dropped silently | `ID <id> has been shadowbanned. The user will not know they are blocked.` |
| `/unban` | Removes the user from both sets | `ID <id> has been unbanned.` |
| `/list_banned` | Shows both lists | `No banned users.` or bullet lists of `#id<id>` entries |

Moderation semantics:

- **Banned** users are told `You have been banned. Your messages will not be
  delivered.` and their messages are not forwarded or confirmed.
- **Shadowbanned** users see no notice and no confirmation; messages are
  silently ignored.
- `banned` takes precedence over `shadowbanned` if a user is in both sets.
- Ban lists are plain in-memory sets (`src/core/block_lists.py`). They are
  **not persisted**: a bot restart clears all bans and shadowbans. They are
  also process-local and not shared between bot instances.
- `/list_banned` prints IDs without an explicit order guarantee.

## Alerts

The admin chat receives `[alert]` messages from the bot itself:

| Source | When | Key | Text |
| --- | --- | --- | --- |
| Notification delivery loop | A `webhook_failed` notification is processed | `webhook_failed:<payment_id or notification id>` | `⚠️ Webhook delivery failed for payment ...` |
| Global error handler | An unhandled exception escapes a handler while processing an update | `unhandled_error:<ExceptionType>` | `Unhandled error in update <update_id> (chat_id=<chat_id>): <ExceptionType>: <message>` followed by a traceback truncated to 1,500 characters |

Alert rules:

- Every alert starts with `[alert]` followed by a space.
- Alerts are deduplicated per key for 300 seconds. The first alert is sent
  immediately; repeats inside the window are counted instead of sent. The next
  unsuppressed alert for the key appends `(suppressed: N)` after a space with
  the count.
- Errors in the error handler itself are logged (`update_error`) before the
  alert is attempted. If sending the alert fails, the bot logs
  `alert_delivery_failed` or `webhook_failed_alert_delivery_failed` and does
  not retry.
- The `chat_id` in an unhandled-error alert is extracted from the update's
  message, edited message, or callback message when available; otherwise it is
  `None`.

Webhook failure alerts are sent even when the owner has no active Telegram
binding — they are operational signals for support, not merchant
notifications. See [Notifications](notifications.md#admin-alerts) for the
delivery details.

## Access control

!!! warning "Admin chat membership grants admin powers"

    The bot checks only that the update comes from `ADMIN_CHAT_ID`. It has no
    separate list of admin user IDs and no per-command permission checks.
    Everyone who can post in the admin chat can:

    - use `/ban`, `/shadowban`, `/unban`, `/who`, `/list_banned`;
    - reply to forwarded user messages, which sends a message to that user.

    Restrict membership of the support group or channel accordingly.

The bot does not expose an endpoint to manage admin users; changing
`ADMIN_CHAT_ID` requires restarting the bot (and affects the command menu and
where support/alerts go).

## Related pages

- [Support chat](support-chat.md) — forwarding flow, `#id` hashtags, and reply
  rules.
- [Notifications](notifications.md) — merchant notifications and alert
  deduplication.
- [Configuration and deployment](configuration.md) — `ADMIN_CHAT_ID` and
  related settings.
