---
title: Webhooks
description: Receive signed server-to-server notifications when AneePay payments complete, and learn about payloads, signatures, retries, and testing.
---

# Webhooks

AneePay notifies your backend about completed payments with signed
server-to-server webhooks. This section describes the payload contract,
signature verification, delivery and retry rules, and how to test the whole
pipeline safely.

## In this section

- [Webhooks overview](overview.md) — when a webhook is sent, the delivery
  pipeline, and webhook versus polling versus redirect.
- [Payload and signature](payload-and-signature.md) — JSON payload v1,
  `X-AneePay-Signature` verification, and reference handlers.
- [Delivery, retries, idempotency](delivery-retries-idempotency.md) — retry
  schedule, at-least-once semantics, and idempotent receivers.
- [Testing webhooks](testing-and-replay.md) — public test endpoint, sandbox
  drills, failure injection, and recovery.

## Related sections

- [Payments](../payments/index.md) — payment creation and status polling.
- [API](../api/index.md) — API authentication and error codes.
- [Dashboard](../dashboard/index.md) — where the webhook secret is managed.
