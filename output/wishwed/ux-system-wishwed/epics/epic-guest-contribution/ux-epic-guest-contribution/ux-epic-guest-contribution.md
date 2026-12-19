---
title: "E02 UX â€” Guest Contribution and Celebration"
status: final
updated: "2026-12-17"
sources:
  - "../../../../epic-guest-contribution.md"
  - "../../../../initiative-wishwed.md"
  - "../../../DESIGN.md"
  - "../../../EXPERIENCE.md"
companions:
  - EXPERIENCE.md
---

# E02 UX â€” Guest Contribution and Celebration

## Context and inherited system

This epic designs the account-free guest journey from public wishlist to confirmed contribution, note, and keepsake. It inherits [DESIGN.md](../../../DESIGN.md) and [EXPERIENCE.md](../../../EXPERIENCE.md). Payment verification and ledger behavior are owned by E03; guest-facing amount selection and overflow choice are owned here.

## Screens and IA

| Surface | Reached from | Purpose | Story / requirement |
|---|---|---|---|
| Public wishlist | Shared URL, QR, invite | Couple story and wishes with live progress | E02-S01 / FR-G01 |
| Amount entry | Wish action | Suggested/custom amount; show remaining target | E02-S02 / FR-G02 |
| Overflow choice | Entered amount exceeds remaining | Choose a wish or use system routing; preview all allocations | E02-S02 / D-03 |
| Payment review | Amount and allocation complete | Show 0% service fee and final total | E02-S02 / D-01 |
| Provider handoff/result | Review confirmed | UPI, card, net banking; pending/success/failure | E02-S03 / FR-G03 |
| Note and keepsake | Server-confirmed payment | Prompted note, Anonymous option, share/download | E02-S04 / FR-G05, G06 |
| Milestone view | Wish page/result | Final Stretch Crew and couple-authored update | E02-S05 / FR-G07 |
| Group contribution | Wish action (P1) | Select group label; share independent split-gift link | E02-S06 / FR-G08 |

## Flows and journeys

### Guest contributes to a wish

1. Open the link without account creation. The couple story and wish list are visible before sign-in or promotional content.
2. Select an active wish; see target, confirmed amount, remaining amount, status, and contribution action.
3. Enter a suggested or custom amount. The selected wish receives up to its remaining amount.
4. If the gift exceeds the remaining amount, choose **Choose a wish** or **Let WishWed route it**. The first lists other active wishes and remaining capacities. The second fills them in the order displayed by the couple.
5. Show each allocation and any remainder going to the coupleâ€™s WishWed Wallet. Explain that the wallet is the coupleâ€™s provider-held unsettled vendor balance. Show 0% WishWed service fee and final payable total.
6. Continue to the payment provider. Pending and failed states do not show as gifts.
7. On server-confirmed success, provide a receipt and the optional note/keepsake flow.

### Concurrent payment fills the selected wish

Refresh the wish state before payment. If it fills during provider checkout, apply the guestâ€™s selected routing choice to current eligible wish capacity. With a named destination, any remainder that destination cannot take goes to the wallet. With system routing, fill eligible wishes in displayed order and put the final unallocated amount in the wallet. The result shows the confirmed allocation.

### Leave a note and share

After confirmed payment, offer one prompt at a time and an optional free-text response. The guest can choose Anonymous. The preview reflects the chosen display name before share/download. No keepÂ­sake is created for pending or failed payment.

### P1 group contribution

Guests may choose Brideâ€™s Squad, Groomâ€™s Side, Friends, or Other. A split-gift link lets each friend pay independently; opening a link creates no reservation or obligation.

## States and edge cases

| Surface | State | Treatment |
|---|---|---|
| Public wish | Fully funded | Keep visible; disable contribution; show Fully Funded. |
| Public wish | Manually closed | Keep visible; disable contribution; show Manually Closed. |
| Amount | Invalid or zero | Keep value, focus field, explain that the amount must be positive. |
| Overflow | No other active wish | Keep both choice labels clear; preview the full remainder in the wallet row. |
| Overflow | Chosen wish has limited capacity | Show amount to chosen wish and wallet remainder before payment. |
| Overflow | System route capacity exhausted | Show allocation in couple display order; remainder goes to wallet. |
| Payment | Pending | â€œPayment pending â€” we havenâ€™t added this gift yet.â€ Allow safe status refresh. |
| Payment | Failed | â€œPayment wasnâ€™t confirmed. No gift has been added.â€ Offer retry or return. |
| Payment | Wish filled concurrently | Recalculate allocation against current state and use the same selected route. |
| Note | Empty | Keep note optional; generate a simple keepsake without one. |
| Privacy | Anonymous selected | Show Anonymous on public card and keepsake; never show contact details. |
| Offline/provider outage | Checkout interruption | Preserve amount and choice; explain that no payment was confirmed. |

## Component and visual deltas

No global token changes. Use a bottom sheet on mobile and a centered dialog on desktop. Overflow uses two radio cards with persistent labels and one allocation summary. Never use a hidden fee, unannounced redirection, or a success animation before server confirmation.

## Microcopy and accessibility

Use â€œGift amount,â€ â€œChoose a wish,â€ â€œLet WishWed route it,â€ â€œWishWed Wallet,â€ and â€œTotal payable.â€ Amount fields expose the rupee prefix to screen readers. Announce updated allocations through a polite live region. Keep radio labels and destination balances in the accessible name. Provide clear text for each payment status and a keyboard-accessible retry.

## Mockups and visual references

The [interactive prototype](../../../mockups/wishwed-ux-prototype.html) covers the public page, amount sheet, overflow options, provider status simulation, note, and keepsake.

## System impact and deferred

None. Uses parent components and D-01 through D-04.

## Open questions

None.

