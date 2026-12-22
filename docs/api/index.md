---
title: API
description: Use the AneePay HTTP API, a JSON server-to-server interface for creating payments, reading statuses, handling webhooks, and reconciling accounts.
---

# API

The AneePay HTTP API is a JSON, server-to-server interface for creating
payments, reading statuses, reconciling transactions, and running the x402
facilitator. All endpoints share the base URL `https://api.aneepay.com`.

## In this section

- [API overview](overview.md) — base URL, content types, conventions, and rate
  limits.
- [Authentication](authentication.md) — Bearer API keys, scopes, `Origin`, and
  `is_safe`.
- [Endpoints](endpoints.md) — the endpoint map for payments, reports, links,
  x402, and gasless checkout.
- [Errors](errors.md) — RFC 7807 problem details and status codes.
- [Webhooks and the API](webhooks.md) — how signed status events relate to the
  read endpoints.
- [OpenAPI and ReDoc](openapi-and-redoc.md) — the OpenAPI 3.1 contract and
  client generation.
- [Changelog](changelog.md) — public API changes and the baseline.
- [Versioning and deprecation](versioning-and-deprecation.md) — compatibility
  rules and deprecation policy.

## Related sections

- [Payments](../payments/index.md) — payment flows and limits.
- [Webhooks](../webhooks/index.md) — payload and signature details.
- [x402](../x402/index.md) — machine-to-machine payments over HTTP.
