---
title: Batch payment contract
description: Reference PolygonBatchPayment for settling one payment across up to 100 recipients, covering fee math, validation rules, events, and errors.
---

# Batch payment contract

`PolygonBatchPayment` settles one payment across up to 100 recipients with
explicit gross amounts. It handles both batch payments and split payments (the
API calculates split gross amounts from basis-point shares before calling the
contract) — see [Split and batch payments](../../payments/split-payments.md).

| Network | Address |
| --- | --- |
| Polygon mainnet (137) | `0x0ECd0410d16Cac80e92402Ba06a14c968E74FBD5` |
| Amoy testnet (80002, sandbox) | `0x3125e52b76a689E05383f63dAf6080f73E0133Ad` |

## Settlement flow

1. The customer's wallet approves the total amount (`sum(amounts)`) to the
   contract.
2. The wallet calls `pay` with the operation id, token, deadline, recipients,
   and gross amounts. FastAPI prepares this calldata; the API never signs or
   broadcasts the transaction.
3. The contract validates the arrays and deadline, computes the 0.5% fee, and
   transfers the total from the payer to itself in one `safeTransferFrom`.
4. If the fee is greater than zero, the contract transfers it to
   `feeRecipient`. It then transfers each recipient's net share. The last
   recipient receives the remaining net amount, so rounding dust stays
   distributed and the contract holds no funds.
5. Any validation failure or transfer failure reverts the whole transaction —
   no recipient is paid partially.

## Function

| Function | Access | Description |
| --- | --- | --- |
| `pay(uint128 operationId, address token, uint256 deadline, address[] calldata recipients, uint256[] calldata amounts)` | anyone | Validates the request and settles all recipients in one transaction |
| `setFeeRecipient(address newRecipient)` | owner | Updates the fee recipient; rejects the zero address |

The contract is `Ownable` and `ReentrancyGuard` only. It has no pause switch,
no token recovery function, no native POL `receive`, and no on-chain replay
guard. It accepts standard ERC-20 tokens only and does not support
fee-on-transfer tokens.

## Gross amounts and fee math

- `amounts` are **gross** amounts in token base units. `total` is their sum.
- `fee = total × 50 / 10000` (50 bps = 0.5%), rounded down.
- `net = total − fee`.
- Each recipient except the last receives
  `amounts[i] × net / total`, rounded down.
- The last recipient receives the remaining `net`, absorbing integer rounding.
- A recipient entry with a zero gross amount is rejected. A computed net share
  of zero is allowed, emits `RecipientPaid` with `amount = 0`, and skips the
  token transfer.

Split payments are a client-side convention on top of this contract: the API
turns basis-point `shares` (sum 10000) into gross amounts, verifies that each
computed gross amount is positive, and passes them to `pay`. The contract itself
does not know about shares or basis points.

## Validation rules

| Rule | Value |
| --- | --- |
| `operationId` | Must be non-zero |
| `token` | Must be non-zero |
| `recipients` / `amounts` | Must have equal lengths; 1..100 entries |
| `deadline` | `block.timestamp <= deadline` |
| Recipient address | Must be non-zero; duplicate addresses are allowed |
| Recipient amount | Must be greater than zero |
| Deadline and link checks | Prepared by the API before the wallet sends the transaction |

The API adds rules the contract does not enforce: split shares must sum to
exactly 10000, amounts are converted using token decimals, and amounts must not
have more decimal places than the token supports
(`422 invalid_amount_precision`). See
[Split and batch payments](../../payments/split-payments.md#errors).

## Events

| Event | When |
| --- | --- |
| `PaymentReceived(uint128 indexed operationId, address indexed payer, address indexed token, uint256 totalAmount, uint256 feeAmount, uint256 netAmount, uint256 recipientCount, bytes32 payloadHash)` | After a successful `pay` call. `payloadHash` is `keccak256(abi.encode(recipients, amounts))` |
| `RecipientPaid(uint128 indexed operationId, address indexed recipient, uint256 amount)` | Once per recipient, including a recipient whose computed net share is zero |
| `FeeRecipientUpdated(address indexed previousRecipient, address indexed newRecipient)` | The owner changed the fee recipient |

AneePay's listener confirms a split or batch payment only after it observes
`PaymentReceived` and validates the matching `RecipientPaid` events. The
resulting webhook includes a `payouts` array with each recipient's net amount
([Webhook payload](../../webhooks/payload-and-signature.md#split-and-batch-payouts)).

## Errors

| Error | Cause |
| --- | --- |
| `InvalidOperationId` | `operationId` is zero |
| `InvalidAddress` | `token` is the zero address |
| `InvalidAmount` | A recipient amount is zero |
| `InvalidArrays` | `recipients` and `amounts` differ in length or are empty |
| `RecipientLimitExceeded` | More than 100 recipients |
| `DeadlinePassed` | `block.timestamp` is past `deadline` |

## Replay and status

The contract does not store processed operation ids, so a second `pay` call
with the same parameters would transfer funds again. The hosted dApp and a
custom client must check payment status before sending and guard against
double submission — see
[Idempotency and retries](../../payments/idempotency-and-retries.md).

## Related sections

- [Contracts overview](index.md) — all published addresses and roles.
- [Standard payment](standard-payment.md) — single-recipient settlement and the shared fee rule.
- [Split and batch payments](../../payments/split-payments.md) — API requests, prepared transactions, and webhook payouts.
- [Amounts, rounding, and limits](../../payments/amounts-rounding-and-limits.md) — fee and share rounding rules.
- [Networks, tokens, and fees](../../payments/networks-tokens-fees.md) — token contracts and who pays gas.
