---
name: E03 Funds and Operations Experience
status: final
updated: "2026-12-17"
design: "../../../DESIGN.md"
sources:
  - "../../../../epic-funds-operations.md"
  - "../../../../initiative-wishwed.md"
---

## Screens and IA

Couple dashboard â†’ KYC verification â†’ withdrawal review â†’ payout status. Operations routes Reports, Payments & Settlements, and Payouts â†’ transaction/report detail â†’ provider action and audit history.

## Key flows

### Withdraw

Show Total gifted, Pending settlement, Ready to withdraw, and WishWed Wallet separately. After required KYC and provider settlement, review amount, verified bank destination, and provider estimate. Mark settled only after provider confirmation.

### Refund/dispute

Search payment by provider reference. Review verified payment and wish allocation. Initiate refund through provider. Keep pending/rejected visible until provider confirmation; on success recalculate wish progress and recognition.

### Moderate

Review report and page. Suspend with clear consequence and reason, or mark reviewed. Record actor, time, reason, and resulting state.

## State patterns

| State | Behavior |
|---|---|
| No activity | Explicit â‚¹0 values for known balances. |
| Data stale | Retain confirmed values with last-updated time. |
| KYC incomplete | Show missing step; mask private fields. |
| Payout pending | Explain provider estimate; not yet settled. |
| Payout failed | Keep request and reference; offer support path. |
| Duplicate event | Show one payment and its event history. |
| Refund pending/rejected | No success state or balance reduction until confirmed. |
| Unauthorized | Block private information and privileged actions. |
| Empty operations queue | Explain no reports or transactions match filters. |

## Component patterns

Four distinct money metrics, provider-status badge, payout stepper, masked bank identifier, transaction timeline, filters/search, audit event row, and suspend/refund confirmation dialog.

## Microcopy and accessibility

Explain the difference between confirmed, pending settlement, ready to withdraw, and wallet. Use semantic table headings and mobile card labels. Announce status refresh; never expose full bank or KYC values in page text or analytics.

## Mockups and visual references

[Couple and operations prototype](../../../mockups/wishwed-ux-prototype.html).

## System impact and deferred

None. No open UX questions; provider onboarding is an external release gate.

