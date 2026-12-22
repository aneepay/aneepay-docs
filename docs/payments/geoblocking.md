---
title: Geo-blocking
description: Learn that AneePay does not geo-block customers or merchants and how to enforce your country restrictions with Cloudflare, Kubernetes, or origin checks.
---

# Geo-blocking

AneePay does not geo-block customers or merchants. If your business needs
country or region restrictions, implement them on your own side — for example
at your edge, in the backend that creates payments, or both.

## What AneePay does not do

AneePay does not restrict payments, hosted checkout, payment links, or API
calls by the customer's country, region, or IP address. There is no
geo-blocking setting in the dashboard or API, and the platform does not
enforce your country policy for you.

Existing platform controls are not geo-blocking:

- `is_safe` checks whether the merchant's web domain is flagged by Google Safe
  Browsing; it does not evaluate the customer's location.
- An API key's IP allowlist restricts which servers can call the API; it does
  not restrict customers from opening `checkout_url`.

## Enforce restrictions on your side

Because AneePay hosts the checkout on its own domain and does not apply your
rules, a restriction on your site is not enough by itself. Use two layers:

1. **Before creating a payment.** Check the customer's country or IP in your
   backend and reject or hide checkout when the customer is outside your
   allowed list. This is the only layer that prevents a new payment from being
   created.
2. **Before fulfillment.** If a customer already has a valid `checkout_url`,
   they can still complete the on-chain payment; AneePay does not block the
   hosted checkout. Verify eligibility again before you release goods or
   services.

## Cloudflare

If your domain is behind Cloudflare, use a WAF custom rule to block or
challenge requests by country at the edge.

1. Open **Security > WAF > Custom rules** in the Cloudflare dashboard.
2. Create a rule with this expression:

    ```text title="Cloudflare WAF expression"
    (ip.src.country in {"XX" "YY"})
    ```

    Replace `XX` and `YY` with the ISO 3166-1 alpha-2 country codes you want to
    block.

3. Set the action to **Block** and deploy the rule.

Cloudflare evaluates `ip.src.country` from the client IP for your proxied
domain only. VPNs and proxies can make a customer appear in another country,
so keep the server-side eligibility check before `POST /payments/` as the
authoritative gate. See the Cloudflare documentation on
[WAF custom rules](https://developers.cloudflare.com/waf/custom-rules/) and
[blocking traffic from specific countries](https://developers.cloudflare.com/waf/custom-rules/use-cases/block-traffic-from-specific-countries/).

## Kubernetes

Kubernetes does not resolve countries by itself. Restrict access at the
cluster edge with an ingress controller, put a geo-aware edge in front of the
cluster, or enforce the check in your application. `NetworkPolicy` controls
pod-to-pod traffic by IP address and port, not geography, so it is not a
geo-blocking mechanism — see
[Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/).

### IP allowlist at the ingress

Ingress-NGINX can restrict clients to specific IP ranges with the
`whitelist-source-range` annotation. This is an IP allowlist, not a country
list, but it works as a coarse restriction for known ranges or when paired
with a geo-aware edge:

```yaml title="ingress.yaml"
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
  annotations:
    nginx.ingress.kubernetes.io/whitelist-source-range: "203.0.113.0/24,198.51.100.0/24"
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: shop
                port:
                  number: 80
```

Replace the example CIDRs with the ranges you allow. Make sure the ingress
controller sees the real client IP through trusted proxy protocol or
`X-Forwarded-For` handling; otherwise the allowlist can check the load
balancer address or a spoofable header. See the
[Ingress-NGINX annotations](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/#whitelist-source-range).

### Country check in a Pod

For country rules inside the cluster, resolve the country in your application
from a GeoIP database or from a trusted edge header, then return `403` before
calling AneePay. If Cloudflare sits in front of your cluster, it sets
`CF-IPCountry`:

```python title="country_gate.py"
from fastapi import Request
from fastapi.responses import JSONResponse

BLOCKED_COUNTRIES = {"XX", "YY"}


async def country_gate(request: Request, call_next):
    country = request.headers.get("CF-IPCountry")
    if country in BLOCKED_COUNTRIES:
        return JSONResponse(status_code=403, content={"detail": "region_not_allowed"})
    return await call_next(request)
```

Only trust `CF-IPCountry` when traffic can reach your app exclusively through
Cloudflare; strip client-supplied `CF-IPCountry` headers at your edge or
enforce the check elsewhere. Replace `XX` and `YY` with the country codes you
want to block.

## Test your restrictions

- Call your site and `POST /payments/` from an allowed and a blocked region,
  or simulate the edge country header in a staging environment.
- Confirm that a blocked customer cannot get a new `checkout_url`.
- Confirm that a previously issued `checkout_url` is not treated as
  authorization to fulfill an order.

## Related sections

- [Refunds and non-features](refunds-cancellations-and-non-features.md) — other
  behaviors AneePay does not implement.
- [Security and privacy](security-and-privacy.md) — API key IP allowlist,
  Origin, and `is_safe`.
- [Security best practices](../security/best-practices.md) — hardening
  checklist for your integration.
- [Create a payment](create-payment.md) — the server-side `POST /payments/`
  call to gate.
