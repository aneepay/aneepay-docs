---
title: Dashboard overview
description: Tour the AneePay merchant dashboard, including sign-in, main pages, what the control panel provides, and what it deliberately leaves to the API.
---

# Dashboard overview

The AneePay dashboard is the merchant control panel on the main site. It is
where you sign in without a password, create and maintain the accounts your
integration uses, watch payments arrive, and export them for accounting.

The dashboard is not a separate host — it lives on `https://aneepay.com`
under a handful of paths, and every page carries the same header: the login
form when you are signed out, the **Logout** button when you are signed in.

!!! note "Merchant dashboard, not partner dashboard"

    This section describes the **merchant** dashboard. The partner program has
    a separate interface of its own — see
    [Partner program](../partner/index.md).

## Signing in

AneePay uses **passwordless login** based on a magic link:

1. Enter your email address in the header form on any page and press **Go**.
   The hint under the field reads: *Magic link valid for 10 minutes.
   Passwordless registration.*
2. Open the message titled **"Your AneePay login link"** and follow the link.

!!! success "The confirmation you see"

    `Login link sent. Check your email (Valid for 10 min).`

| Property  | Value                                                                       |
| --------- | --------------------------------------------------------------------------- |
| Validity  | 10 minutes from the moment it was sent                                      |
| Reuse     | Single use — opening the same link twice fails                              |
| Landing   | Always the accounts list at `/accounts/`, even if you requested it elsewhere |
| Session   | Lasts up to 2 weeks and ends with **Logout** in the header                  |

- Signing in for the first time with an email address creates the profile for
  it automatically — there is no separate registration step.
- An expired, already-used, or malformed link opens the **Invalid Token** page
  ("We apologize, but the token used for this link has expired or is
  invalid."). Go back and request a fresh link.
- If you are already signed in, opening the site takes you straight to
  `/accounts/`.
- If you have no merchant accounts yet, you land on the account creation form
  at `/accounts/create/` automatically.

## Pages

| Page                     | URL                                      |
| ------------------------ | ---------------------------------------- |
| Accounts list            | `/accounts/`                             |
| Create an account        | `/accounts/create/`                      |
| Edit an account          | `/accounts/<account_id>/update/`         |
| API keys of an account   | `/accounts/<account_id>/api-keys/`       |
| Delete an account        | `/accounts/<account_id>/delete/`         |
| Payments list            | `/dashboard/payments/`                   |
| CSV export               | `/dashboard/payments/export/`            |
| Ledger CSV export        | `/dashboard/ledger/export/`              |
| Payment links            | `/dashboard/links/`                      |
| Public payment link page | `/p/<slug>`                              |
| Account metrics          | `/accounts/<account_id>/metrics/`        |

The dashboard navigation has **Accounts**, **Payments**, and **Payment Links**
tabs. **Payment Links** lists link slugs, QR codes, kind, status, token and
network, deadline, successful payment count, and a **Close** action, with a
form to create standard, split, and batch links.

The **Accounts** page also has a **Telegram notifications** card to connect
or disconnect a Telegram account for merchant commands and push notifications.
See [Connect Telegram](../telegram-bot/connect-telegram.md).

## What the dashboard gives you

| Capability                                            | Where                                          |
| ----------------------------------------------------- | ---------------------------------------------- |
| Create, edit, and delete merchant accounts            | Accounts tab                                   |
| Create, scope, and revoke API keys                    | **API Keys** on the account card               |
| Read your account UUID and webhook secret             | Account card                                   |
| Domain safety status (`Fine` / `Not Safe`) and how to fix a flag (web accounts) | Account card                    |
| Open the wallet on Polygonscan                        | **Scan Transactions** on the account card      |
| Payments of all your accounts with filters            | Payments tab                                   |
| Export the filtered payment list to CSV               | **Export CSV** on the Payments tab             |
| Export ledger entries to CSV                          | **Export ledger CSV** on the Payments tab      |
| Create, share, and close payment links                | Payment Links tab (`/dashboard/links/`)        |
| Generate split shares and batch recipients CSV files  | **Create a payment link** form                 |
| Per-account Prometheus metrics                        | **Account Metrics (Prometheus)** / the Account column |
| Connect or disconnect Telegram notifications          | **Telegram notifications** card on the accounts page ([details](../telegram-bot/connect-telegram.md)) |

## What the dashboard does not do

| Not available                     | Instead                                                            |
| --------------------------------- | ------------------------------------------------------------------ |
| Creating payments                 | The API: [`POST /payments/`](../payments/create-payment.md)        |
| Refunds, cancellations, subscriptions | [Non-features](../payments/refunds-cancellations-and-non-features.md) |
| Rotating the webhook secret       | [Account setup](../getting-started/account-setup.md#webhook-secret) |
| Passwords, profiles, team members | One profile per email address; login is the magic link only        |
| Withdrawals and payouts           | The [partner dashboard](../partner/index.md) only                  |

## In this section

| Page                                            | Covers                                                       |
| ----------------------------------------------- | ------------------------------------------------------------ |
| [Accounts](accounts.md)                         | Create, edit, delete; channel, fields, validation, domain safety |
| [API keys](api-keys.md)                         | Create, scope, IP-restrict, and revoke API keys              |
| [Payments and export](payments-and-export.md)   | Payment list, filters, details, payments and ledger CSV      |
| [Payment links](payment-links.md)               | Create standard, split, and batch links; CSV format; QR; close |
| [Metrics](metrics.md)                           | Per-account Prometheus metrics and their meaning             |

## Related sections

- [Account setup](../getting-started/account-setup.md) — what every account
  field means for your integration.
- [Payment links API](../payments/payment-links.md) — link parameters, status values, and the customer flow.
- [Reconciliation](../payments/reconciliation.md) — the API counterpart of the
  payments list and CSV export.
- [Troubleshooting](../troubleshooting.md) — symptom-to-fix table, including
  dashboard errors.
- [Security best practices](../security/best-practices.md) — handling API keys
  and the webhook secret.
