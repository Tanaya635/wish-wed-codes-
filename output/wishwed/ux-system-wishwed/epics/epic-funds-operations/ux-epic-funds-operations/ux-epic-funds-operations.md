---
title: "E03 UX â€” Funds, Payouts, and Operations"
status: final
updated: "2026-12-17"
sources:
  - "../../../../epic-funds-operations.md"
  - "../../../../initiative-wishwed.md"
  - "../../../DESIGN.md"
  - "../../../EXPERIENCE.md"
companions:
  - EXPERIENCE.md
---

# E03 UX â€” Funds, Payouts, and Operations

## Context and inherited system

This epic covers the coupleâ€™s funds dashboard, provider KYC and withdrawal journey, and internal moderation/payment operations. It inherits [DESIGN.md](../../../DESIGN.md) and [EXPERIENCE.md](../../../EXPERIENCE.md). Cashfree Easy Split is the selected provider; the WishWed Wallet is a view of unsettled vendor funds in the provider flow, not a separately issued wallet.

## Screens and IA

| Surface | Reached from | Purpose | Story / requirement |
|---|---|---|---|
| Funds dashboard | Couple home | Total gifted, pending settlement, ready to withdraw, wallet, wish progress, notes | E03-S02 / FR-C05 |
| KYC status and form | Payout setup | Collect required information, explain verification, mask sensitive fields | E03-S03 / FR-C06 |
| Withdrawal review | Ready balance / wallet | Confirm eligible amount, verified destination, provider estimate | E03-S03 / FR-C06, D-06 |
| Withdrawal status | Dashboard history | Show submitted, processing, settled, failed state | E03-S03 / FR-C06 |
| Moderation queue/detail | Operations navigation | Review report and suspend violating page | E03-S05 / FR-A01 |
| Payment/settlement ledger | Operations navigation | Find intent, event, settlement, fee, adjustment, payout | E03-S04 / FR-A02 |
| Refund/dispute detail | Ledger row | Request provider refund; track dispute and audit trail | E03-S04 / FR-A03 |

## Flows and journeys

### Couple reviews and withdraws funds

1. Dashboard labels **Total gifted**, **Pending settlement**, **Ready to withdraw**, and **WishWed Wallet** separately.
2. Each value has a short definition and last-updated time. The Wallet line says it reflects provider-held unsettled vendor funds.
3. If KYC is incomplete, **Finish verification** opens a step list of provider-required details. Sensitive values are masked after entry.
4. Once verified and funds are eligible, **Withdraw** opens a review with amount, bank account ending, and current provider estimate.
5. Submission shows a receipt/reference and **Processing**. The dashboard changes only on provider status updates.

### Operations reconciles a payment

1. Search or filter by provider reference, couple, amount, date, or status.
2. Payment detail links the intent, server verification event, wish allocation, settlement, refund, and payout records.
3. A refund review displays the full amount and original payment method. The admin submits the refund through the provider workflow.
4. The ledger remains â€œRefund pendingâ€ until the provider confirms. A provider rejection creates an unresolved exception and support follow-up, not a false refund success.
5. A confirmed refund updates the wish and related milestone state under the PRDâ€™s reversal rules.

### Operations reviews a page report

1. Queue row shows couple/page, report reason, timestamp, and status.
2. Page detail previews the public experience and preserves report context.
3. Authorized operator marks reviewed or suspends. Suspension confirmation states that the page will stop accepting contributions.
4. Audit detail records operator, time, reason, and result.

## States and edge cases

| Surface | State | Treatment |
|---|---|---|
| Dashboard | No gifts | Show â‚¹0 for each distinct balance; never imply missing provider data is zero. |
| Dashboard | Provider status stale | Show last update and refresh; preserve last confirmed values. |
| KYC | Incomplete | Identify missing step; do not show bank data in error copy. |
| KYC | Verification pending/failed | Explain pending; on failure show the providerâ€™s safe reason and next action. |
| Withdrawal | Not eligible | Explain unsettled funds or missing KYC; disable submit. |
| Withdrawal | Provider pending | Show processing and provider estimate; do not mark settled. |
| Withdrawal | Provider failure | Preserve request and amount, show safe next step, create operations exception. |
| Ledger | Duplicate webhook | Display one logical payment with event history; no double amount. |
| Refund | Pending/rejected | Do not reduce confirmed totals until provider confirms the adjustment; rejected refund remains an exception. |
| Refund after full funding | Confirmed | Recalculate status/progress and revoke recognition tied to reversed transaction. |
| Moderation | No report | Empty queue explains no action is needed. |
| Moderation | Suspended | Public page cannot take contributions; preserve audit trail. |
| Permission | Unauthorized staff | Hide private details and block action with a plain permission message. |

## Component and visual deltas

No global token changes. Use compact but spacious balance cards, explicit status definitions, masking for bank data, searchable operations tables, and a transaction timeline. Operations tables switch to labeled cards on mobile and retain provider references.

## Microcopy and accessibility

Use â€œPending settlement,â€ â€œReady to withdraw,â€ â€œWishWed Wallet,â€ and â€œEstimated arrival.â€ Never use â€œavailableâ€ without explaining whether funds are settled. Bank fields announce their labels and masked state. Status updates use a polite live region. Destructive actions require a labeled confirmation that describes their effect. Tables have semantic headers and a responsive card alternative.

## Mockups and visual references

The [interactive prototype](../../../mockups/wishwed-ux-prototype.html) shows the couple balances, KYC-verified example, withdrawal estimate, operations queue, and provider ledger.

## System impact and deferred

None. Provider approval remains a release gate in the initiative; it is not a UX decision.

## Open questions

None.

