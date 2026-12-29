---
title: Support chat
description: How the AneePay Telegram bot forwards user messages to the support chat, how support replies, message limits, unsupported types, and moderation effects.
---

# Support chat

The bot doubles as a simple support relay between a user's private chat and the
configured support admin chat (`ADMIN_CHAT_ID`). It does not store the
conversation in AneePay; forwarding is done through Telegram.

## User to support

Any user in private chat (other than the admin chat itself) can write to the
bot. The bot validates the message, checks moderation, forwards it to the
support chat, and sends the user a confirmation.

### Supported content

| Content type | Forwarded | Limit |
| --- | --- | --- |
| Text | Yes, preserving Telegram formatting entities | 4,000 characters |
| Animation | Yes | Caption up to 1,000 characters |
| Audio | Yes | Caption up to 1,000 characters |
| Document / file | Yes | Caption up to 1,000 characters |
| Photo | Yes | Caption up to 1,000 characters |
| Video | Yes | Caption up to 1,000 characters |
| Voice message | Yes | Caption up to 1,000 characters |

Every forwarded message ends with a blank line and a hashtag with the user's
Telegram ID, for example:

```text
My payment is still pending, can you check it?

#id123456789
```

Text messages are forwarded with `parse_mode=HTML` using Telegram's
`html_text` (entities such as links and bold are preserved, markup characters
are escaped). Media messages are copied to the admin chat with the original
caption plus the `#id` hashtag.

| Situation | Reply to the user |
| --- | --- |
| Text longer than 4,000 characters | `Message is too long (max 4000 characters). Please shorten it and try again.` |
| Media caption longer than 1,000 characters | `Caption is too long (max 1000 characters). Please shorten it and try again.` |
| Message forwarded successfully | Reply `Message sent!`, deleted after 5 seconds when `REMOVE_SENT_CONFIRMATION` is enabled (default) |

The confirmation deletion runs as a background task; if deleting the
confirmation fails, the error is logged as `notification_task_failed` and does
not affect delivery to support.

### Moderation effect on forwarding

| Moderation state | What the user sees | Forwarded to support |
| --- | --- | --- |
| Allowed | `Message sent!` confirmation | Yes |
| Banned | `You have been banned. Your messages will not be delivered.` | No |
| Shadowbanned | Nothing — the message is silently dropped | No |

Ban and shadow-ban lists are in memory and reset on bot restart. Moderation
commands are documented in [Admin chat and moderation](admin-moderation.md).

### Unsupported message types

For content types the bot cannot forward (for example stickers, polls,
locations, contacts, dice), it replies:

```text
This message type is not supported. Please send something else.
```

Telegram service updates are ignored silently instead of producing a warning:
new and left chat members, video chat start/end/participants events,
auto-delete timer changes, chat photo changes, successful payments, proximity
alerts, chat title changes, and pinned messages.

### Edited messages

Telegram delivers message edits separately from new messages. The bot does
**not** forward edits. Instead, in both the user chat and the admin chat it
replies:

```text
Edited message won't be visible to the recipient. Please send a new message.
```

Send a new message if the content changed. In the admin chat the edit event is
also logged as `admin_edit_ignored`.

## Support to user

Support replies by using Telegram's **Reply** feature on a message forwarded to
the admin chat. The bot expects the forwarded message to contain the trailing
`#id<telegram_user_id>` hashtag and copies the admin's reply (text, photo,
document, or any other copyable content) to that user.

### Extracting the recipient

The bot reads the last Telegram entity of the replied message and requires it
to be a hashtag of the form `#id<digits>`:

| Situation | Bot reply in the admin chat |
| --- | --- |
| No hashtag entity at the end of the replied message | `Could not extract user ID from reply!` |
| Hashtag is not `#id<digits>` (too short or non-numeric suffix) | `Invalid user ID for reply!` |
| Copying the reply to the user fails (for example the user blocked the bot) | `Failed to send message to user! Error: <Telegram error>` |

The same extraction is used by `/who`, `/get`, `/ban`, `/shadowban`, and
`/unban`, so these commands also require replying to a forwarded message with
the `#id` hashtag. If a ban command is sent without a reply, it is ignored.

### User information: `/who` and `/get`

Reply to a forwarded message with `/who` (or the alias `/get`) to get a compact
card:

```text
Name: Ivan Petrov
ID: 123456789
Username: @ivan
```

Rules for the card:

- `Name` joins the first and last name, or shows the first name alone, or an
  empty value if Telegram returns no name.
- `Username` is prefixed with `@`, or shows `no` when the user has no username.
- Invalid or missing `#id` hashtag produces the extraction error texts above.
- If Telegram fails to return chat info, the bot replies
  `Failed to get user info! Error: <Telegram error>`.

`/get` works the same way as `/who` but is intentionally not registered in the
admin command menu.

### Messages that are not replies

If someone posts a non-command message in the admin chat without using the
reply feature, the bot replies:

```text
This message is not a reply to any other message!
```

Service messages (new or left chat members) and bot commands are excluded from
this warning. Commands that are not recognized are ignored.

If the admin replies with a message type that cannot be copied to a user, such
as a Telegram poll, the bot warns:

```text
This message type cannot be forwarded to the user.
```

## What is not supported

- No ticket IDs, conversation history, attachments archive, or search.
- No multi-chat support routing or escalation between operators.
- No per-user support settings.
- The bot forwards each message as it arrives and relies on Telegram for
  delivery. If an admin deletes the forwarded message, the reply context with
  the `#id` hashtag is lost.
- Support access is controlled only by membership in the configured admin
  chat — see the security note in
  [Admin chat and moderation](admin-moderation.md#access-control).

## Related pages

- [Admin chat and moderation](admin-moderation.md) — admin commands, bans,
  and alerts.
- [Commands and payment cards](commands.md) — merchant commands in private
  chat.
- [Troubleshooting](troubleshooting.md#support-chat) — forwarding and reply
  problems.
