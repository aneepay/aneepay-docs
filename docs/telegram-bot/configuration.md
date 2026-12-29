---
title: Configuration and deployment
description: Configure the AneePay Telegram bot environment, polling and webhook modes, Docker deployment, health checks, and quality gates.
---

# Configuration and deployment

The bot is a Python 3.12 aiogram 3 service in the `telegram/` directory. It
reads configuration from environment variables and from a local `.env` file
(see `telegram/.env.example`
in the monorepo). Environment variables set on the process take precedence over
`.env`.

## Environment variables

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `BOT_TOKEN` | Yes | — | Telegram bot token from BotFather (secret) |
| `ADMIN_CHAT_ID` | No | `-1003920376231` | Support/admin chat ID; negative for groups and channels |
| `REMOVE_SENT_CONFIRMATION` | No | `true` | Delete the `Message sent!` confirmation after 5 seconds |
| `DEBUG` | No | `true` | `true`: polling mode and console logs; `false`: webhook mode and JSON logs |
| `WEBHOOK_DOMAIN` | Required when `DEBUG=false` | — | Public base URL for the Telegram webhook; startup fails if missing in webhook mode |
| `WEBHOOK_PATH` | No | `/webhook` | Webhook path appended to `WEBHOOK_DOMAIN` |
| `APP_HOST` | No | `0.0.0.0` | Interface for the webhook aiohttp server |
| `APP_PORT` | No | `9000` | Port for the webhook server and webhook-mode health check |
| `CUSTOM_BOT_API` | No | — | Local Bot API server base URL; when set, Telegram API calls go through it (`is_local=True`) |
| `PROXY` | No | `socks5://172.18.0.1:1080` | SOCKS5 proxy for Telegram API connections; set empty to disable |
| `LOG_LEVEL` | No | `INFO` | structlog level: `DEBUG`, `INFO`, `WARNING`, or `ERROR` |
| `ANEEPAY_API_BASE_URL` | No | `http://fastapi:8080` | FastAPI base URL for payment reads |
| `ANEEPAY_INTERNAL_BASE_URL` | No | `http://django:8000` | Django base URL for `/internal/telegram/*` |
| `TELEGRAM_INTERNAL_TOKEN` | Yes | — | Shared bearer secret for Django internal endpoints and FastAPI service reads (secret) |
| `ANEEPAY_API_TIMEOUT_SECONDS` | No | `10.0` | Timeout for requests to FastAPI and Django |
| `NOTIFICATIONS_POLL_INTERVAL` | No | `5.0` | Seconds between notification outbox polls |
| `NOTIFICATIONS_BATCH_SIZE` | No | `50` | Notifications requested per poll; Django caps the limit at 100 |

!!! warning "Keep `TELEGRAM_INTERNAL_TOKEN` in sync"

    The same secret must be configured in three services:

    - **Django** — authorizes `/internal/telegram/*` (required when
      `DEBUG=False`; Django fails to start without it in production).
    - **FastAPI** — authorizes the bot's service read of account payments
      (`GET /accounts/{account_id}/payments`); otherwise the bot gets `401`.
    - **Bot** — sends the token as `Authorization: Bearer ...` to both
      services.

    Do not reuse this token for merchant API keys.

## Polling and webhook modes

### Polling (`DEBUG=true`, default)

- On start the bot calls `delete_webhook` and begins long polling with the
  update types its handlers can process.
- Suitable for development and the default local stack.
- Run one bot instance; a second instance on the same token causes Telegram
  `Conflict` errors and duplicate notifications.
- The container health check verifies the bot process is running in `/proc`.

### Webhook (`DEBUG=false`)

- `WEBHOOK_DOMAIN` is mandatory; without it startup fails with validation error
  `webhook_domain is required when debug is false`.
- The bot calls `set_webhook` with `url = WEBHOOK_DOMAIN + WEBHOOK_PATH`,
  `drop_pending_updates=True`, and the update types its handlers use.
- It starts an aiohttp server on `APP_HOST:APP_PORT` with:
  - `GET /health` returning `{"status": "ok"}`;
  - the Telegram webhook endpoint at `WEBHOOK_PATH`, handled by aiogram's
    `SimpleRequestHandler`.
- `aiohttp.access` logs are silenced; application logs remain structured on
  stdout.
- Put the bot behind HTTPS (the webhook URL must be publicly reachable) and
  keep `APP_PORT` consistent with the health check and any reverse proxy.

### Custom Bot API and proxy

| Setting | Effect |
| --- | --- |
| `CUSTOM_BOT_API` | Switches the aiogram session to a local Bot API server. Used for self-hosted Bot API and for the fake Bot API in the integration seam test |
| `PROXY` | Creates an `AiohttpSession(proxy=...)`; applies in both polling and webhook modes. Empty value disables the proxy |

## Logging

The bot uses structlog with stdlib logging integration:

- `DEBUG=true` renders human-readable console output.
- `DEBUG=false` renders JSON lines, one event per line.
- Timestamps are ISO-8601 and include the event name, level, logger name, and
  structured fields.

Useful events for diagnostics include `bot_starting_polling`,
`bot_starting_webhook`, `bot_shutdown`, `shutdown_signal_received`,
`admin_chat_not_found`, `update_error`, `notifications_pull_failed`,
`notifications_ack_failed`, `notification_sent`, `notification_send_failed`,
`notification_skipped_no_binding`, `telegram_binding_*`, and
`telegram_forbidden_deactivating_binding`.

## Lifecycle

On startup the bot:

1. Loads `Settings` and configures logging.
2. Creates the aiogram `Bot` (proxy and optional custom Bot API session).
3. Builds the dispatcher with HTTP clients, services, middleware, and routers.
4. Registers bot commands: `/help` for all users and the admin command menu
   for `ADMIN_CHAT_ID`.
5. Starts the background notification delivery task.
6. Starts polling or the webhook server.

On `SIGINT` or `SIGTERM` it logs `shutdown_signal_received`, stops polling or
cleans up the webhook server, cancels the notification task, and closes the
HTTP clients and Telegram session before exiting. The compose service sets
`stop_grace_period: 30s` so shutdown finishes cleanly.

## Docker deployment

The bot has its own compose file,
`telegram/docker-compose.yaml`:

| Property | Value |
| --- | --- |
| Service | `aiogram` |
| Container | `aneepay-bot` |
| Network | External `aneepay-network` (same network as Django and FastAPI) |
| Port | `9000` (webhook mode) |
| Environment | `.env` via `env_file` |
| Command | `uv run python -m src.main` |
| Build target | `build` (development image with bind mount) |
| Restart policy | `unless-stopped` |
| Health check | `python3 -m src.core.healthcheck` every 30 s, timeout 5 s, 3 retries |
| Stop grace period | 30 s |

### Bring the stack up

The main AneePay stack must be running first so the external
`aneepay-network` and the included Telegram service file exist. From the
repository root:

```bash
cp telegram/.env.example telegram/.env
# Edit telegram/.env: set BOT_TOKEN and TELEGRAM_INTERNAL_TOKEN, and APP/WEBHOOK
# values for webhook mode if needed.

docker compose -f telegram/docker-compose.yaml up -d --build
docker compose -f telegram/docker-compose.yaml logs -f aiogram
```

The bot is also part of the root compose project's `include` list, so it starts
with the whole stack when `telegram/.env` is present. To run it standalone
against an already running AneePay stack, use the same
`docker compose -f telegram/docker-compose.yaml ...` commands.

### Production image

The `telegram/Dockerfile` defines three stages:

| Stage | Content |
| --- | --- |
| `build` | Installs dependencies with `uv` using `pyproject.toml` and `uv.lock` |
| `prerelease` | Runtime dependencies without dev group |
| `production` | Minimal Python 3.12 slim image, non-root `appuser` (UID/GID 1000), project virtualenv on `PATH`, `EXPOSE 9000`, Docker `HEALTHCHECK` calling `python -m src.core.healthcheck`, `CMD ["python", "-m", "src.main"]` |

The production image is published to GHCR as
`ghcr.io/<owner>/aneepay-telegram` by the `publish-docker.yml` workflow on
version tags of the form `telegram.YYYY.MM.DD`. In the production `swarm/`
deployment the `aiogram` service pulls the published image and joins the
`aneepay-network`; it receives the same shared `TELEGRAM_INTERNAL_TOKEN`,
`BOT_TOKEN`, `ADMIN_CHAT_ID`, webhook domain, and `TELEGRAM_BOT_USERNAME`
configuration via environment variables.

### Health checks

`python -m src.core.healthcheck` is stdlib-only and exits with `0` when healthy:

| Mode | Check |
| --- | --- |
| Polling (`DEBUG=true`) | Scans `/proc` for a process whose command line contains `src.main` |
| Webhook (`DEBUG=false`) | Requests `http://127.0.0.1:${APP_PORT}/health` with a 3-second timeout and requires HTTP 200 |

## Local development and quality gates

Without Docker, from the `telegram/` directory:

```bash
uv sync
uv run python -m src.main
```

Unit tests do not use the network or a real bot token — `tests/conftest.py`
provides test values for `BOT_TOKEN`, `ADMIN_CHAT_ID`, and
`TELEGRAM_INTERNAL_TOKEN`:

```bash
cd telegram
uv run ruff check .
uv run ruff format --check .
uv run pytest
```

The PR gate `quality-telegram.yml` runs `ruff check`, `ruff format --check`,
and `pytest` with coverage (`fail_under = 85`, diff coverage on new lines at
least 85%). The nightly notification seam test runs against a fake Telegram
Bot API configured through `CUSTOM_BOT_API` (compose overlay
`.github/compose/telegram-seam.yaml`) and verifies the path from the payment
listener through the `TelegramNotification` outbox to the bot and an
acknowledgement.

## Related pages

- [Architecture and internal API](architecture.md) — components, data model,
  and endpoint contracts.
- [Notifications](notifications.md) — delivery loop behaviour and settings.
- [Troubleshooting](troubleshooting.md) — runtime and routing issues.
