---
title: Connect Telegram
description: Link a Telegram account to your AneePay profile from the dashboard, understand one-time token rules and binding conflicts, and disconnect the bot.
---

# Connect Telegram

A Telegram account becomes useful for merchant commands and notifications only
after it is **bound** to an AneePay profile. The binding is owned by the
profile and is managed in Django; the bot caches it in memory for fast handler
checks.

## Connect from the dashboard

1. Sign in to the [dashboard](../dashboard/overview.md) and open
   [`/accounts/`](../dashboard/accounts.md).
2. Find the **Telegram notifications** card at the top of the page. It shows
   one of these states:

   | State shown | Meaning |
   | --- | --- |
   | `Not connected` | No active binding exists for your profile |
   | `Connected as @username` | Binding exists and the stored Telegram username is known |
   | `Connected` | Binding exists, but Telegram reported no username |

3. Press **Connect Telegram** (`POST /dashboard/telegram/link/`). The
   dashboard issues a fresh one-time token and displays a message like:

   ```text
   Send this command to the Telegram bot (valid for 10 minutes): /start <token>
   ```

4. Open the bot in Telegram and send exactly that command:
   `/start <token>`. The same token works as a Telegram deep link:
   `https://t.me/<bot-username>?start=<token>`. The bot username comes from
   `TELEGRAM_BOT_USERNAME` (the default is `anee_dev_bot`); the dashboard
   itself displays the command rather than redirecting to Telegram.
5. On success the bot replies:

   ```text
   Telegram connected to your AneePay account
   ```

   Reload the accounts page — the card now shows `Connected as @username`.

!!! note "The dashboard must be configured"

    If `TELEGRAM_BOT_USERNAME` is empty, pressing **Connect Telegram** returns
    an error message `Telegram bot is not configured` and does not issue a
    token.

## Token rules

Link tokens are single-use and short-lived on purpose.

| Property | Behaviour |
| --- | --- |
| Length | 32 random bytes, URL-safe encoding |
| Stored form | Only the SHA-256 hash is persisted in `TelegramLinkToken`; the raw token is shown once |
| Validity | 10 minutes from issue (`LINK_TOKEN_TTL`) |
| Reuse | Single use — redeeming marks the token as used |
| Reissue | Requesting a new token invalidates all previous unused tokens of the same profile immediately |

If the token is unknown, expired, or already used, the bot replies:

```text
This link is invalid, expired, or already used. Please generate a new link in your AneePay dashboard.
```

Generate a fresh link from the dashboard and send the new `/start <token>`
command.

## Binding rules

| Situation | Result |
| --- | --- |
| Telegram user is not bound, profile has no active binding | New active binding is created |
| Same Telegram user redeems a token for the same profile | Existing binding is reactivated and its username is refreshed |
| Profile already has an active binding to **another** Telegram account | Rejected; the bot replies `This AneePay account is already connected to another Telegram account. Disconnect it first.` |
| Telegram user was bound to a different profile and redeems a fresh token | Previous binding is deactivated and the Telegram account is bound to the new profile |
| Internal backend is unreachable or returns an unexpected error | The bot replies `Could not connect to AneePay right now. Please try again later.` |

A profile has at most one active binding, and a Telegram user has at most one
active binding. `TelegramLinkToken`, `TelegramBinding`, and
`TelegramNotification` live in the Django `telegram` app — see
[Architecture and internal API](architecture.md#data-model).

## What the binding enables

| Feature | Requires an active binding | Behaviour without a binding |
| --- | --- | --- |
| `/status <payment-id>` | Yes | Replies that payment status is available after connecting the account |
| `/payments` | Yes | Replies that payments are available after connecting the account |
| Payment and webhook notifications | Yes | No notification is enqueued at event time |
| Support messages | No | Any private-chat user can contact support |

!!! warning "Notifications are not backfilled"

    A notification is created only when the owner already has an active
    binding at the moment the event happens. Connecting Telegram later does
    not deliver notifications for past payments; use `/payments` or the
    dashboard to review them.

## How the bot finds your binding

The bot keeps an in-memory cache of bindings (`BindingStore`):

- After a successful link, the Telegram user is cached immediately.
- On every `/status`, `/payments`, or `payments:` inline-button update, the
  binding middleware refreshes the cached entry from Django
  (`GET /internal/telegram/binding/accounts/`). This restores a binding after a
  bot restart and updates the list of account IDs owned by the profile.
- If Django says the binding is inactive, the cache entry is dropped.
- If the refresh call fails, the bot keeps the existing cached binding rather
  than breaking the command.

Because the cache is process-local, it is empty after a restart until the next
merchant command refreshes it.

## Disconnect

You can disconnect in two ways:

### From the dashboard

Press **Disconnect** on the **Telegram notifications** card
(`POST /dashboard/telegram/unlink/`). Django marks the active binding inactive
with the reason `unlinked` and flashes `Telegram disconnected`. If no active
binding exists, the dashboard flashes `Telegram is not connected`.

### From Telegram

Send `/unlink` to the bot:

```text
Telegram disconnected
```

The bot removes the cached binding and calls Django to deactivate it. If the
internal backend is unavailable, the bot still removes its local cache and
replies:

```text
Could not disconnect Telegram right now. Please try again later.
```

After disconnection, notifications are no longer enqueued for that profile
until it connects again with a fresh token. Binding deactivation reasons are
recorded in `TelegramBinding.last_error`: `unlinked` from manual
disconnection, `bot_blocked` when Telegram reports that the user blocked the
bot, and `rebound` when the Telegram account moved to another profile.

## Related pages

- [Commands and payment cards](commands.md) — what you can do after connecting.
- [Notifications](notifications.md) — what the bot sends to a connected account.
- [Troubleshooting](troubleshooting.md#connecting-telegram) — link errors and
  recovery steps.
