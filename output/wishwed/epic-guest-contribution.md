---
title: "E02 — Guest Contribution and Celebration"
status: draft
parent: "initiative-wishwed.md"
source: "../../input/wishwed_product_requirements_document_prd.md"
---

# E02 — Guest Contribution and Celebration

## Outcome and boundary

Guests can browse a couple’s public wishes, submit a contribution through checkout, and receive an optional personal digital follow-up. E02 owns the guest-facing payment journey; E03 owns authoritative payment verification, ledger entries, and balance changes.

## Stories and acceptance criteria

### E02-S01 — Browse wishes and see progress

As a guest, I want to see each wish’s goal and current progress so I can choose how to help.

- **AC1:** Given a published wishlist, when a guest opens it, then each wish shows its title, target, confirmed collected amount, remaining amount, and Available, In Progress, Fully Funded, or Manually Closed status.
- **AC2:** Given a wish reaches its target through confirmed contributions, when the page refreshes, then it displays Fully Funded and disables contribution actions.
- **AC3:** Given the guest is anonymous or has chosen anonymous display, when they view the public page, then the page does not expose private contact or financial data and does not reveal an anonymous contributor’s identity.

Source: FR-G01, FR-G04, privacy rules in §7.

### E02-S02 — Choose an amount and review checkout

As a guest, I want to choose a suggested or custom contribution and see the full amount before payment so I can decide confidently.

- **AC1:** Given an active wish, when the guest opens contribution checkout, then they can choose a suggested amount or enter a custom amount.
- **AC2:** Given a contribution amount, when the guest reaches payment review, then the system shows the contribution, a ₹0 WishWed service fee, and the final total before payment begins; WishWed absorbs provider processing fees.
- **AC3:** Given the contribution exceeds a wish’s remaining amount, when the guest reviews payment, then checkout offers two choices: select an active destination wish, or let the system route the excess to any eligible active wish.
- **AC4:** Given the guest selects a destination wish, when checkout calculates the allocation, then it shows the amount assigned to the original wish and the selected destination before payment.
- **AC5:** Given the guest selects system routing, when checkout calculates the allocation, then it fills other eligible active wishes in the couple’s displayed wish order and shows that allocation before payment.
- **AC6:** Given the guest-selected destination cannot accept all the excess, or system routing cannot allocate all the excess across eligible active wishes, when payment succeeds, then the unallocated remainder is credited to the couple’s wallet through the payment provider’s approved settlement model.
- **AC7:** Given the excess is caused by another payment completing while this payment is in progress, when the server confirms this payment, then it applies the selected routing choice and credits any unallocated remainder to the couple’s wallet.

Source: FR-G02 and §5.2; settled routing and fee policies D-01 and D-03 through D-04.

### E02-S03 — Complete a contribution

As a guest, I want to pay with an available Indian payment method so my contribution can reach the couple.

- **AC1:** Given checkout is available, when the guest chooses UPI, card, or net banking, then the system sends the payment through the configured regulated aggregator.
- **AC2:** Given a payment is pending or failed, when its status is shown, then the wish’s confirmed total does not increase and no success-only recognition or keepsake is issued.
- **AC3:** Given the server verifies payment success, when the contribution is confirmed, then the guest sees a confirmation and E03 records the authoritative balance update.
- **AC4:** Given the payment provider reports an error or is unavailable, when the guest attempts payment, then the system reports that payment was not confirmed and does not represent the contribution as successful.

Source: FR-G03 and transaction rules in §5.2.

### E02-S04 — Leave a note and receive a keepsake

As a guest, I want to add a prompted note and receive a shareable keepsake so my contribution feels personal.

- **AC1:** Given a confirmed payment, when the guest opens the follow-up, then they can submit an optional note using a prompt such as a memory, marriage advice, or dance song.
- **AC2:** Given the guest enables anonymous display, when their note appears on a public surface or keepsake, then their name is hidden.
- **AC3:** Given a confirmed payment, when the confirmation card is generated, then it identifies the supported wish and includes the guest’s note when one was submitted.
- **AC4:** Given payment is pending or failed, when the guest returns from checkout, then no successful-payment keepsake is generated.

Source: FR-G05, FR-G06.

### E02-S05 — Recognize shared milestones

As a guest, I want to see when our contributions reach a milestone so I can share in the couple’s progress.

- **AC1:** Given confirmed contributions reach 50% or 100% of a wish target, when a guest views the wish, then the corresponding couple-authored update is available if the couple supplied one.
- **AC2:** Given a confirmed contribution moves a wish into or through the final 20% of its target, when the contribution is confirmed, then the guest receives the Final Stretch Crew badge.
- **AC3:** Given a payment is reversed, when the system recalculates the wish, then it applies the source PRD’s balance and milestone reversal rules.

Source: FR-G07 and §5.2. The final stretch is the last 20% of the target (D-05).

### E02-S06 — Tag a group or coordinate a split gift (P1)

As a guest, I want to identify my group or share a split-gift link so friends can coordinate a larger contribution.

- **AC1:** Given group tallies are enabled, when a guest contributes, then they can choose Bride’s Squad, Groom’s Side, Friends, or Other and the couple can view group totals.
- **AC2:** Given a guest shares a split-gift link, when friends open it, then each friend can independently contribute through guest checkout without an account or a reserved payment commitment.
- **AC3:** Given a split-gift link points to a wish that is no longer active, when a friend opens it, then the system shows that the wish cannot receive contributions and offers the couple’s other active wishes.

Source: FR-G08. Group labels and split-gift semantics are settled in D-10.

