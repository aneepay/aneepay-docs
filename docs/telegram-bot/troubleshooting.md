---
title: Telegram bot troubleshooting
description: Fix common AneePay Telegram bot problems by symptom, covering connecting accounts, commands, support chat, notifications, and runtime health.
---

# Telegram bot troubleshooting

Symptom → cause → fix for the Telegram bot. If the problem is not listed,
check the bot logs (see [Logging](configuration.md#logging)) and contact
support with the relevant event names and timestamps.

## Connecting Telegram

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Bot replies `This link is invalid, expired, or already used. Please generate a new link in your AneePay dashboard.` | Token older than 10 minutes, already redeemed, replaced by a newer token, or typo in the command | Press **Connect Telegram** again and send the new `/start <token>` command promptly |
| Bot replies `This AneePay account is already connected to another Telegram account. Disconnect it first.` | The profile already has an active binding to a different Telegram account | Press **Disconnect** in the dashboard, then connect the new Telegram account with a fresh token |
| Bot replies `Could not connect to AneePay right now. Please try again later.` | Bot cannot reach Django, or `TELEGRAM_INTERNAL_TOKEN` does not match Django | Check the bot logs for `telegram_binding_link_failed`, verify `telegram` and `django` services, and make sure `TELEGRAM_INTERNAL_TOKEN` is identical in bot and Django |
| Dashboard shows `Telegram bot is not configured` | `TELEGRAM_BOT_USERNAME` is empty in Django settings | Set `TELEGRAM_BOT_USERNAME` (for example `aneepay_bot`) and restart Django |
| Dashboard still shows `Not connected` after the bot replied with success | Page not refreshed, or binding check failed | Reload `/accounts/`; verify `TelegramBinding.is_active` is true in Django admin |
| Bot no longer responds to `/status` or `/payments` with payment data after it used to work | Binding was deactivated (dashboard **Disconnect**, `/unlink`, or bot blocked) | Reconnect Telegram from the dashboard |
| Bot stopped sending notifications after the user blocked it | Telegram returned `TelegramForbiddenError`; the bot deactivated the binding with reason `bot_blocked` | Unblock the bot in Telegram and connect the account again with a fresh token |

## Commands

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `/status` replies `Payment status is available after you connect your AneePay account. Use the Connect Telegram button in your AneePay dashboard.` | No active binding for this Telegram account | Connect Telegram from the dashboard |
| `/status` replies `Provide a valid payment ID in UUID format...` | Argument is missing or not a UUID | Pass the payment UUID, for example `/status 550e8400-e29b-41d4-a716-446655440000` |
| `/status` replies `Payment not found` for a payment you own | Wrong payment ID, payment belongs to another profile, or account list is stale | Check the payment ID in the dashboard; confirm the payment's account belongs to the profile bound to this Telegram user |
| `/status` or `/payments` replies `Could not ... right now. Please try again later.` | FastAPI or Django is unreachable, or the internal token is rejected (`401`) | Check service health, network connectivity from `aneepay-bot` to `fastapi`/`django`, and that `TELEGRAM_INTERNAL_TOKEN` matches in FastAPI, Django, and the bot |
| `/payments` replies `No accounts are linked to your Telegram profile.` | The bound profile owns no accounts | Create or add accounts under the same profile in the dashboard |
| `/payments` replies `No payments for this filter` | Filters exclude all payments | Choose `Status: any` and `Period: all` |
| Callback answer shows `Invalid payment filter` | Callback data is malformed or not recognized by the current bot version | Press `/payments` again to regenerate fresh buttons |
| Account selection buttons appear for only some profiles | More than one account exists on the profile; single-account profiles query the account directly | Expected behaviour — select the account button |
| Plain `/start` gets no greeting in the admin chat | Support handlers are disabled in `ADMIN_CHAT_ID` | Use a private chat with the bot for support commands |
| Bot command menu shows only `/help` | Only `/help` is registered for the default scope; `/status`, `/payments`, `/start`, `/unlink` are handled but not listed | Use the commands directly; admin chat has its own menu |

## Support chat

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| User does not receive a confirmation after sending a message | User is shadowbanned, the message was too long, the type is unsupported, or the confirmation was already auto-deleted after 5 seconds | Check moderation lists with `/list_banned`; shorten the message; send supported content |
| User sees `You have been banned. Your messages will not be delivered.` | User is in the banned set | Use `/unban` in the admin chat if the block was a mistake |
| User sees `Message is too long (max 4000 characters)...` or `Caption is too long (max 1000 characters)...` | Message exceeds forwarding limits | Shorten the message or caption and send again |
| User sees `This message type is not supported. Please send something else.` | Unsupported content type such as sticker, poll, location, or contact | Ask the user to send text, photo, video, audio, document, or voice |
| User sees `Edited message won't be visible to the recipient. Please send a new message.` | Message edits are not forwarded by design | Send the corrected text as a new message |
| Support messages are not reaching the admin chat | `ADMIN_CHAT_ID` points to the wrong chat, the bot is not a member of that chat, or the user is banned/shadowbanned | Verify `ADMIN_CHAT_ID` (negative for groups/channels), add the bot to the chat, check `/list_banned` |
| Admin gets `This message is not a reply to any other message!` | Admin wrote a regular message in the admin chat without replying to a forwarded user message | Use Telegram's **Reply** on the forwarded message with `#id...` |
| Admin gets `Could not extract user ID from reply!` or `Invalid user ID for reply!` | The replied message has no valid trailing `#id<digits>` hashtag | Reply to the original forwarded message, not to a manually typed or edited message |
| Admin gets `Failed to send message to user! Error: ...` | User blocked the bot, deleted their account, or no longer accepts messages | The bot cannot deliver the reply; the user must unblock the bot or start it again |
| Admin gets `This message type cannot be forwarded to the user.` | Admin replied with a Telegram poll or another non-copyable type | Reply with text, photo, document, or other copyable content |
| Admin sees no reply from bot when sending `/who`, `/ban`, or another admin command without replying to a message | Ban and lookup commands require a reply; commands without a reply are ignored | Reply to the forwarded user message that contains the `#id` hashtag |

## Notifications

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Owner never receives payment notifications | No active binding at the time the payment status changed; notifications are not backfilled | Connect Telegram and verify with `/payments`; only new events notify |
| Owner stopped receiving notifications | Binding deactivated (`unlinked`, `bot_blocked`, or re-bound to another profile) | Reconnect Telegram from the dashboard |
| Notifications are delayed | Poll interval (`NOTIFICATIONS_POLL_INTERVAL`, default 5 s); Telegram rate limit; retry-after sleep | Wait a few seconds; check logs for `notification_retry_after` and `notifications_pull_failed` |
| A notification was delivered twice | At-least-once delivery after crash or unsuccessful acknowledgement, or multiple bot instances polling the same outbox | Ensure a single bot instance; duplicate delivery is expected in at-least-once mode |
| Notifications are not being pulled at all | Bot is down, cannot reach Django, `TELEGRAM_INTERNAL_TOKEN` mismatch (`401`), or rate limit exceeded (`429`) | Check container health, bot logs, and token value in Django and bot |
| Notification item is acknowledged but not sent | Item had `telegram_user_id: null` because the binding was inactive at pull time, or the message kind was skipped for a user without a binding | Expected: skipped items are logged as `notification_skipped_no_binding` |
| `webhook_failed` notifications are missing | Webhook delivery did not reach the terminal `failed` state, the owner had no active binding, or the notification was deduplicated | Check webhook delivery records and logs; see [Webhooks](../webhooks/overview.md) |
| Admin chat gets repeated `[alert] ⚠️ Webhook delivery failed...` messages | Each terminal failure creates an alert with key `webhook_failed:<payment_id>`; repeats are deduplicated within 300 seconds | Fix the merchant's webhook endpoint; review the delivery retry policy |
| Admin chat does not get unhandled error alerts | Exception occurred inside alert delivery, or the admin chat ID is wrong | Check logs for `alert_delivery_failed`; verify `ADMIN_CHAT_ID` |
| Duplicate notifications after restart | Cursor and delivered cache are in memory; unacknowledged items are pulled again after restart | Ensure acknowledgements succeed (`notifications_ack_failed` in logs); at-least-once is expected |

## Runtime and deployment

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Bot exits at startup with `webhook_domain is required when debug is false` | `DEBUG=false` in webhook mode without `WEBHOOK_DOMAIN` | Set `WEBHOOK_DOMAIN` or use `DEBUG=true` for polling |
| Container is unhealthy in webhook mode | `APP_PORT` mismatch, aiohttp server not started, or `GET /health` failing | Verify `APP_PORT`, check logs for `bot_starting_webhook`, test `/health` inside the container |
| Container is unhealthy in polling mode | No process with `src.main` in its command line | Make sure the container command is `python -m src.main` (compose uses `uv run python -m src.main`) |
| Log warning `admin_chat_not_found` at startup | `ADMIN_CHAT_ID` is wrong or the bot cannot see that chat | Add the bot to the support chat and set the correct negative chat ID |
| Telegram requests fail or time out locally | Default `PROXY` points to a local SOCKS5 proxy that is not running | Set `PROXY=` (empty) or start the proxy |
| Bot works only against a local Bot API | `CUSTOM_BOT_API` points to a local server | Ensure that server is reachable and set `CUSTOM_BOT_API` consistently with its address |
| Admin chat receives `[alert] Unhandled error in update...` | A handler raised an unexpected exception | Read the exception and traceback in the alert and logs (`update_error`); report it with the event details |

### Diagnostics checklist

1. **Container health:** `docker compose -f telegram/docker-compose.yaml ps`
   shows `aiogram` healthy; logs show `bot_starting_polling` or
   `bot_starting_webhook`.
2. **Network:** the bot container is attached to `aneepay-network` and can
   resolve `django` and `fastapi`.
3. **Secrets:** `BOT_TOKEN` is valid; `TELEGRAM_INTERNAL_TOKEN` matches in the
   bot, Django, and FastAPI.
4. **Binding:** `TelegramBinding.is_active` is true for the owner and
   `last_error` shows the expected state.
5. **Outbox:** `TelegramNotification` records are created and
   `acknowledged_at` becomes set after delivery; check `telegram_user_id`
   resolution on the internal endpoint when notifications are skipped.
6. **Logs:** search for `notifications_pull_failed`, `notifications_ack_failed`,
   `notification_send_failed`, `telegram_binding_*`, and `update_error`.

## Related pages

- [Connect Telegram](connect-telegram.md) — binding and token rules.
- [Commands and payment cards](commands.md) — command behaviour and errors.
- [Support chat](support-chat.md) — forwarding and reply rules.
- [Notifications](notifications.md) — delivery semantics and message formats.
- [Architecture and internal API](architecture.md) — endpoint contracts.
- [Troubleshooting](../troubleshooting.md) — general AneePay troubleshooting.
