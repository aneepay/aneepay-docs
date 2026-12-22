---
title: Hosted checkout and dApp
description: Learn how the AneePay hosted checkout page renders payments, guides customers through the dApp flow, and supports gasless USDC checkout.
---

# Hosted checkout and dApp

`checkout_url` renders a payment page hosted by AneePay. The customer never
installs anything: they scan a QR code or open a MetaMask deep link, confirm
the payment in their wallet, and are redirected back to your site.

## What the page shows

- The receiving **wallet** (`account.wallet`), the **amount**, and the payment
  **description** as a memo.
- A **QR code** (base64 PNG) and a MetaMask **deep link**
  (`https://metamask.app.link/dapp/…`) so the page opens inside the wallet app.
- A **Pay** button that drives the dApp flow below.

## Payment flow inside the dApp

```mermaid
sequenceDiagram
    participant C as Customer
    participant D as Hosted checkout (dApp)
    participant W as Wallet
    participant S as Smart contract
    participant B as AneePay backend
    C->>D: open checkout_url (QR / deep link)
    D->>W: connect (EIP-6963, fallback window.ethereum)
    D->>W: wallet_switchEthereumChain (add chain if missing)
    D->>B: fresh status check (already paid?)
    D->>S: paused() check
    D->>W: balance check, fee preview (calculateAmounts)
    D->>W: token approve (allowance) if needed
    D->>S: processPayment(...) / PolygonBatchPayment.pay(...)
    S-->>D: PaymentProcessed / PaymentReceived + RecipientPaid
    D->>B: wait for backend confirmation (status polling)
    D->>C: redirect to success_url / fail_url
```

Step by step:

1. **Wallet discovery.** The page announces itself with **EIP-6963**
   (multi-provider discovery) and accepts any announced provider, falling back
   to `window.ethereum`. If no wallet is found, it offers to open the page in
   the MetaMask app (deep link) or links to the MetaMask download page.
2. **Network switching.** The wallet is switched to the payment's network with
   `wallet_switchEthereumChain`, with `wallet_addEthereumChain` as fallback:

    | Network | chainId | RPC | Explorer |
    | --- | --- | --- | --- |
    | Polygon Mainnet | `0x89` (137) | `polygon-rpc.com` | polygonscan.com |
    | Polygon Amoy (sandbox) | `0x13882` (80002) | `polygon-amoy-bor-rpc.publicnode.com` | amoy.polygonscan.com |

    The native currency for gas is **POL**.

3. **Fresh status check.** Before anything is signed, the page reads the current
   status from the public `GET /payments/{id}` endpoint. If the payment is
   already `success`, the button locks ("already paid"); if `failed`, the flow
   stops.
4. **Contract health (standard payments).** For a standard payment the dApp
   calls `paused()` on `PolygonStandardPayment` — while the contract is paused,
   payments are rejected. Split and batch payments use `PolygonBatchPayment`,
   which has no pause switch.
5. **Balance and fee.** The token's `decimals()`/`symbol()` are read from the
   contract, the amount is converted to base units
   (`parseUnits(amount, decimals)`), the customer's balance is checked, and the
   0.5% fee is previewed from the payment amount. Prepared split and batch
   payments use the `preview` returned by the API, which matches the contract
   rounding.
6. **Allowance.** If the allowance to the payment contract is insufficient, the
   page requests an ERC-20 `approve` first; if it is already sufficient, that
   step is skipped. The gasless path skips this step entirely.
7. **Contract call.** For standard payments, gas is estimated (fallback limit
   300 000), then the transaction is sent:
    - Standard payment (`payment_type: A`) in USDC on Polygon mainnet →
      gasless: the wallet signs an EIP-3009 authorization and AneePay broadcasts
      it ([gasless payments](gasless-payments.md));
    - Standard payment (`payment_type: A`) in USDT or DAI →
      `processPayment(operationId, token, amount, recipient)`.
    - Split (`payment_type: B`) and batch (`payment_type: D`) payments: the API
      has already prepared the unsigned `PolygonBatchPayment.pay(operationId,
      token, deadline, recipients, amounts)` call and its preview. The
      customer's wallet approves the total to the Batch contract and sends the
      prepared transaction; the customer pays gas in POL, including for USDC. A
      payment created from a [payment link](payment-links.md) is prepared when
      the customer clicks **Pay**.
8. **Receipt verification.** The page waits for the receipt and checks
   `status == 1`. For standard payments it finds `PaymentProcessed` for the
   `operationId` and verifies token and amount. For split and batch payments it
   finds `PaymentReceived`, verifies operation id, payer, token, total, fee,
   net, recipient count, and `payloadHash`, and checks the matching
   `RecipientPaid` events against the preview.
9. **Backend confirmation.** The page polls until the backend marks the payment
   `success` (the same confirmation chain your webhook receives —
   [finality](../getting-started/payment-lifecycle.md)).
10. **Redirect.** After confirmation the browser goes to your `success_url`.
    On errors it goes to `fail_url` (with a reason query parameter) — except
    for a customer-initiated wallet rejection, where a retry button is shown
    instead of redirecting.

## Gasless USDC

A standard USDC payment on Polygon mainnet is paid with a signature, not a
transaction: the page asks the wallet to sign an EIP-712 authorization, sends it
to AneePay, and the operator broadcasts the transfer. The customer needs no POL
and sees no `approve` prompt.

Every other path — USDT, DAI, any split or batch payment, and sandbox — sends a
transaction from the customer's wallet, and the page says so before the button
is pressed. The page never switches from one path to the other without telling
the customer.

Details, limits, and errors: [Gasless payments](gasless-payments.md).

## Things you cannot customize

The hosted page is a fixed product surface: amount, token, network, wallet,
description, and the two redirect URLs come from the payment and your account.
There is no theming or custom HTML on the checkout page; your branding lives
on `success_url`/`fail_url`.

## What the dApp does not do

- It does not change the amount, token, or recipient — those are fixed by the
  payment record at preparation time (or by the payment link).
- It does not cancel the payment; if the customer leaves without paying, a
  standard payment stays `pending` and a prepared split or batch payment stays
  `prepared`
  ([non-features](refunds-cancellations-and-non-features.md)).
- It never asks for seed phrases or private keys — only standard wallet
  connection and transaction prompts.

!!! warning "The redirect is not the source of truth"
    A customer can close the tab after paying (or never reach the redirect).
    Finalize orders from the signed webhook or a confirmed
    [status poll](status-and-polling.md).

## Native token (POL) is not accepted

The payment contracts accept **only ERC-20 tokens**. Sending native POL to a
contract address reverts; `PolygonBatchPayment` has no native receive function
and no owner recovery function. Gas is paid by the customer's wallet in the
usual way.

## Related sections

- [Payment links](payment-links.md) — reusable link flow that prepares split, batch, or standard payments.
- [Split and batch payments](split-payments.md) — prepared transactions, preview, and payout webhooks.
- [Gasless payments](gasless-payments.md) — the standard USDC signature path.
- [Status and polling](status-and-polling.md) — confirmation polling and public status reads.
- [Batch payment contract](../developers/contracts/batch-payment.md) — `pay`, events, and rounding.
