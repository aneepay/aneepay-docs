---
title: Account metrics
description: Expose account payment and ledger counters as Prometheus metrics and learn how to scrape them for monitoring and alerting.
---

# Account metrics

Each account exposes its payment and ledger counters as a **Prometheus**
endpoint. You can scrape it with your own Prometheus server and build dashboards
or alerts in your own Grafana. The dashboard links to the endpoint from two
places:

- the **Account Metrics (Prometheus)** button on the [account card](accounts.md#the-account-card);
- the **Account** column of the [payments list](payments-and-export.md#columns).

```text
GET /accounts/<account_id>/metrics/
```

The response is plain text in the Prometheus exposition format
(`text/plain; version=0.0.4; charset=utf-8`). Every series carries these base
labels:

| Label           | Meaning                                                          |
| --------------- | ---------------------------------------------------------------- |
| `account_id`    | Account UUID                                                     |
| `account_domain` | Account domain; empty for `telegram` and `offline` accounts     |
| `channel`       | Account channel: `web`, `telegram`, or `offline`                  |

!!! warning "Anyone with the URL can read it"

    The endpoint is addressed by the account UUID and is **not** protected by
    your session or by an API key. Treat the metrics URL as a secret: do not
    publish it, and scrape it only from infrastructure you control.

## Available metrics

### Payment metrics

| Metric                                    | Type    | Meaning                                              |
| ----------------------------------------- | ------- | ---------------------------------------------------- |
| `payments_in_progress`                    | Gauge   | Payments in `pending` state (live count)   |
| `payments_successful_total`               | Gauge   | Lifetime number of successful payments               |
| `payments_failed_total`                   | Gauge   | Lifetime number of failed payments                   |
| `payments_processing_duration_seconds_count` | Gauge | Number of confirmed payments measured                |
| `payments_processing_duration_seconds_sum` | Gauge   | Total confirmation time of those payments, seconds   |
| `payments_processing_duration_seconds_bucket{le="..."}` | Gauge | Cumulative count per duration bucket |

All series are exported as gauges: the `*_total`, `_count`, `_sum`, and
`_bucket` values are cumulative figures that Prometheus scrapes repeatedly.

#### Duration buckets

`payments_processing_duration_seconds_bucket` is exported with cumulative
upper bounds `le` of:

```text
0.1, 0.5, 1.0, 2.5, 5.0, 10.0, 30.0, 60.0, inf
```

(`inf` is the open-ended last bucket, equivalent to `+Inf` in native
Prometheus histograms.)

The measured duration of a payment is the time between its creation and its
confirmation (`confirmed_at - created_at`), recorded when the payment is
confirmed. Failed payments are counted in `payments_failed_total` but do not
contribute to the duration histogram.

### Ledger metrics

Ledger metrics aggregate confirmed ledger entries. They are exported only when
the account has ledger rows, and add these labels to the base label set:

| Label           | Meaning                                                       |
| --------------- | ------------------------------------------------------------- |
| `token`         | Lowercase token symbol, for example `usdt`, `usdc`, or `dai`  |
| `chain_id`      | Numeric chain ID, or an empty string when no chain is recorded |
| `operation_type` | `payment` or `refund`                                        |
| `payment_type`  | `A` (standard), `B` (splits), `C` (confirmed), `D` (batch)    |

| Metric                     | Type  | Meaning                                             |
| -------------------------- | ----- | --------------------------------------------------- |
| `ledger_operations_total`  | Gauge | Number of ledger operations in the group            |
| `ledger_gross_total`       | Gauge | Sum of gross amounts in the group, token units      |
| `ledger_fee_total`         | Gauge | Sum of fees in the group, token units               |
| `ledger_net_total`         | Gauge | Sum of net amounts in the group, token units        |

Ledger values are lifetime aggregates grouped by the labels above — fees,
gross volume, and net volume split by token, chain, operation type, and payment
type. They are not date-filtered. Use the [payments list](payments-and-export.md)
or the [reconciliation API](../payments/reconciliation.md) when you need a
specific period.

### How the numbers are maintained

- `payments_in_progress` is computed at scrape time from the current
  `pending` payments, so it follows the real state of the account.
- The counters and histogram data are updated when a payment reaches its final
  state, which is why they are lifetime figures for the account — they are not
  reset by filters or by exports.
- Ledger metrics are recalculated from confirmed ledger entries at scrape time,
  so they reflect all recorded payments and refunds for the account.

## Scraping

Point Prometheus at the endpoint of every account you operate:

```yaml
scrape_configs:
  - job_name: aneepay-account
    metrics_path: /accounts/<account_id>/metrics/
    static_configs:
      - targets: ["aneepay.com"]
```

Then add Prometheus as a data source in your Grafana and build panels or
alerts from the queries below.

Useful starting queries:

```promql
# Successful payments across your accounts
sum(payments_successful_total)

# Payments waiting right now
sum(payments_in_progress)

# Share of payments confirmed within 10 seconds
sum(payments_processing_duration_seconds_bucket{le="10.0"})
  /
sum(payments_processing_duration_seconds_count)

# Gross volume by token across your accounts
sum by (token) (ledger_gross_total)

# Fees by payment type and operation type
sum by (payment_type, operation_type) (ledger_fee_total)
```

!!! note "Not the same as the payment list"

    Metrics are cumulative figures for monitoring and alerting. For
    period-accurate reporting — "how many payments succeeded this month" —
    use the [payments list](payments-and-export.md) or the
    [account payments API](../payments/reconciliation.md), which can be
    filtered by date and status. Ledger metrics are also lifetime aggregates,
    not a replacement for the ledger CSV export.

## Related sections

- [Accounts](accounts.md) — where the metrics button lives.
- [Payments and export](payments-and-export.md) — the list behind the
  counters.
- [Reconciliation](../payments/reconciliation.md) — the API equivalent for
  reporting.
