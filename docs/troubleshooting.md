# Troubleshooting

Symptom → cause → fix. If your problem is not listed, bring the `request_id` (API
errors) or the payment `operation_id` to [support](#support).

## Payment creation fails

| Symptom | Likely cause | Fix |
| ------- | ------------ | --- |
| `401 invalid_api_key` | The `Authorization` header is missing, is not `Bearer ak_...`, or the key is unknown, malformed, or revoked | Check that your server sends the key from `ANEEPAY_API_KEY` and that the key was not revoked ([API keys](dashboard/api-keys.md)). The full key is shown only at creation, so create a new key if it is lost. All key failures return the same 401. |
| `403 ip_not_allowed` | The request comes from an IP outside the key's allowlist | Add the egress IP to the key, or use a key without an allowlist. |
| `403 scope_denied` | The key lacks the scope the endpoint needs, for example `payments:write` on `POST /payments/` | Add the scope to the key, or create a key that carries it. |
| `403 account_not_safe` | Web account domain flagged `is_safe: false` | Complete the reputation review or test with `?sandbox=yes` (bypasses the check). |
| `403 domain_mismatch` | Browser `Origin` host ≠ web account `domain` | Call from your server (no Origin) or fix the registered domain. |
| `403 account_error` | The key authenticated, but the account record could not be loaded | Retry once; if it persists, contact support with `request_id`. |
| `422 validation_error` | Bad `amount`/`token`/`network`, `description` > 500 characters, or unknown field | Read `errors[]`; unknown fields such as `"amt"` are rejected. |
| `422 split_owner_not_recipient` | Account wallet missing from split `recipients` | Add the account wallet with a non-zero share. |
| `422 split_sandbox_unsupported` | Split payments are not available in sandbox for your account | Contact support. |
| `503 split_payment_unavailable` | Split payments are not available on this network | Use regular payments, or contact support. |
| `500 payment_creation_failed` / `internal_error` | Transient server issue | Retry with backoff; if persistent, contact support with `request_id`. |

## Checkout / customer side

| Symptom | Likely cause | Fix |
| ------- | ------------ | --- |
| Customer sees a generic error on `checkout_url` | Payment already resolved (double redirect) or unknown id | Redirect only to `checkout_url` returned by `POST /payments/`; do not construct it yourself. |
| QR does nothing | Poor screen/scan conditions | Use the **Pay with MetaMask** deeplink under the QR — same payload. |
| Transaction reverts in the wallet | Wrong network, insufficient token balance/allowance, zero amount, native POL instead of a token | dApp handles switching/approval automatically; manual payments must be on the right network with enough USDT/USDC/DAI + POL gas. |
| Customer sent a different amount | Amount is fixed at creation | Payment does not complete as expected; the on-chain transaction either reverts or does not match — customer retries with the exact amount. |
| Payment stuck in `pending` | Waiting for 12 confirmations; customer never actually sent the transaction; wrong network paid | Check the explorer with `payment_details.tx_hash` / `operation_id`; wait for confirmations; if the customer paid on the wrong chain, funds are not on Polygon — retry on the correct network. |
| Redirect to `success_url` did not happen | Customer closed the tab early | Do not rely on redirects for fulfillment — use webhooks/polling ([Status and polling](payments/status-and-polling.md)). |

## Webhooks

| Symptom | Likely cause | Fix |
| ------- | ------------ | ----- |
| No webhook at all | `status_url` empty on the account; payment not `success`; no `status_url` at confirmation time | Set `status_url`; confirm `GET /payments/{id}` shows `success`; payments confirmed before the URL was set are never delivered — reconcile from [the payments list](payments/reconciliation.md). |
| Webhook receiver returns `401` | Signature computed over re-serialized JSON, wrong secret, or body mutated by middleware | Verify HMAC-SHA256 over the **raw bytes** with constant-time compare ([Payload and signature](webhooks/payload-and-signature.md)). |
| Webhooks stop after ~4 minutes | Endpoint failing all 8 attempts (backoff window ≈ 4 min 14 s) | Fix the endpoint; missed events are recovered by reconciliation ([Delivery and retries](webhooks/delivery-retries-idempotency.md)). |
| Duplicate webhooks | At-least-once delivery by design | Dedupe by `event_id` (UNIQUE constraint), respond 2xx. |
| Webhook rejected before reaching you | `status_url` points to a private, loopback, or reserved address | Use a public HTTPS endpoint (tunnel for local testing). |
| Fulfillment triggered by sandbox payment | Missing `is_sandbox` gate | Block real-world actions when `is_sandbox: true` ([Sandbox](sandbox.md)). |

## Status and reconciliation

| Symptom | Likely cause | Fix |
| ------- | ------------ | ----- |
| `404 payment_not_found` on a payment you created | Typo'd id, or looking at another environment's payment | Compare with `POST /payments/` response / payments list; sandbox and production payments are separate records. |
| Payments list empty | Filters too narrow, or the account has no payments yet | Widen `created_from`/`created_to`; remember naive datetimes are treated as UTC. |
| `403 account_id_mismatch` on the payments list | The API key belongs to a different account than `account_id` in the path | Use the key of the account you are reading, or correct the path. |
| CSV export `429` | Rate limit 60 requests/min | Slow down; the limit is per IP address on the dashboard export. |
| CSV export `413` | More than 10 000 rows in one export | Narrow the date range. |
| `GET /payments/{id}` returns 403 | Unexpected: this endpoint is public | You are probably calling an account-scoped route; check the path. |

## Account and security

| Symptom | Likely cause | Fix |
| ------- | ------------ | ----- |
| Account marked "unsafe" | Domain reputation review (`is_safe: false`) | Wait for review or contact support; use `?sandbox=yes` meanwhile. |
| Lost API key | The full key is shown only once, at creation, and cannot be recovered | Create a new key with the same scopes, deploy it, then revoke the old one ([API keys](dashboard/api-keys.md)). |
| A key stopped working | It was revoked, or its IP allowlist no longer matches your egress IP | Create a replacement key, or fix the allowlist. A revoked key cannot be restored. |
| Lost `webhook_secret` | You did not copy it, or it was rotated for you | It stays visible on the account card in the dashboard — copy it again. Rotation is an operator action (no self-service endpoint); ask support if you suspect a leak ([Account setup](getting-started/account-setup.md)). |
| Cannot log in | Magic link expired (10 min) | Request a new link; check spam. |
| `429` rate limited | Per-IP limits enforced by the application: payment read 600/min, `/x402/verify` 120/min, payment status 120/min, CSV export 60/min | Honour `Retry-After` and back off; see [Errors — 429](errors/index.md#429-rate-limited). |

## Support

<https://t.me/aneepay>

Include when possible:

- `request_id` from the problem+json body (or the exact HTTP status + `code`);
- payment `operation_id` / `event_id`;
- timestamps with timezone, and environment (production vs `?sandbox=yes`).
