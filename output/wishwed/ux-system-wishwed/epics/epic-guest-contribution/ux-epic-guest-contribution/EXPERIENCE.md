---
name: E02 Guest Contribution Experience
status: final
updated: "2026-12-17"
design: "../../../DESIGN.md"
sources:
  - "../../../../epic-guest-contribution.md"
  - "../../../../initiative-wishwed.md"
---

## Screens and IA

Public wishlist â†’ wish detail â†’ amount entry â†’ overflow choice when needed â†’ allocation and total review â†’ provider payment â†’ pending/failed/confirmed result â†’ optional note â†’ keepsake. P1 adds group label and split-gift sharing.

## Key flows

### Pay with excess

Show the selected wishâ€™s remaining amount. Offer **Choose a wish** or **Let WishWed route it**. The latter fills eligible wishes in the coupleâ€™s displayed order. Any amount not placed on active wishes goes to the coupleâ€™s WishWed Wallet provider-balance view. Show allocation, â‚¹0 WishWed service fee, and payable total before provider handoff.

### Payment result and keepsake

Pending or failure means no gift is counted and no keepsake is issued. After server-confirmed success, show receipt, optional prompt, Anonymous toggle, and share/download actions.

### Group contribution (P1)

Select Brideâ€™s Squad, Groomâ€™s Side, Friends, or Other. Every split-gift link user pays independently; no amount is reserved before confirmation.

## State patterns

| State | Behavior |
|---|---|
| Wish funded/closed | Keep visible; disable contribution and label status. |
| Invalid amount | Inline error; preserve entry. |
| No route capacity | Allocate visible capacity; show wallet remainder. |
| Pending | Explicitly say gift not counted yet; status refresh available. |
| Failed | State no gift was added; offer retry or return. |
| Concurrent fill | Recalculate from server state; reflect final route in result. |
| Anonymous note | Show Anonymous publicly; protect contact data. |
| Provider offline | Preserve selection; do not show success. |

## Component patterns

Wish card and progress bar from the parent system; amount chips and numeric field; two-choice overflow radio group; per-wish allocation summary; fee/total rows; single-layer payment sheet; shareable keepsake card.

## Microcopy and accessibility

Use explicit status text and exact rupee values. Announce allocation changes. Minimum 48px touch controls; radio choice includes its full label and helper text; focus moves to errors. The Anonymous option has a visible label.

## Mockups and visual references

[Guest contribution prototype](../../../mockups/wishwed-ux-prototype.html).

## System impact and deferred

None. No unresolved UX decisions.

