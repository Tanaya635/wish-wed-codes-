---
title: "WishWed MVP Initiative"
status: draft
source: "../../input/wishwed_product_requirements_document_prd.md"
updated: "2026-12-17"
---

# WishWed MVP Initiative

## Purpose and source

This initiative turns the WishWed v1.0 MVP PRD into four product epics with journey-shaped stories and acceptance criteria. It serves engaged couples setting up a wedding or home fund, guests contributing without an account, and the internal operations team. The source PRD is [WishWed product requirements](../../input/wishwed_product_requirements_document_prd.md).

## Outcome

Couples can publish a useful wishlist, guests can contribute and leave a personal message, and couples can safely receive settled funds. The pilot will measure couple activation, guest contribution conversion, average contribution value, bundle upgrade rate, net take rate, and payment/payout reliability; the PRD does not set numerical targets for these measures.

## Scope

- **MVP:** Couple account and profile, wishlist creation and publishing, public guest browsing, contribution checkout, verified payment updates, notes and keepsakes, milestones, KYC and withdrawals, and essential admin payment and moderation operations.
- **Paid bundle:** One-time Wedding Bundle at ₹499 for the pilot. Guest service fee is 0% during the pilot; WishWed absorbs payment-processing fees.
- **Later:** Wish merging and squad/side tallies and group chip-in (both P1 in the source PRD).
- **Out of scope:** Merchant inventory, brand collaborations, physical return-gift fulfillment, and a full e-commerce marketplace.

## Shared rules

- Only server-verified successful payments change confirmed contribution totals. Pending and failed payments do not issue milestone recognition or keepsakes.
- Wish totals must remain transaction-safe under simultaneous payment confirmations; duplicate gateway callbacks must not double-count.
- When a contribution exceeds a wish’s remaining balance, checkout offers two choices: select an active destination wish, or let the system route excess through eligible active wishes in the couple’s displayed wish order. Any amount that cannot be allocated goes to the couple’s WishWed Wallet view. This view represents the couple’s unsettled balance with the payment provider; WishWed does not hold or issue stored value.
- Guests do not need accounts. Public pages must not reveal private financial details or contributor contact details; anonymous contributors remain anonymous publicly.
- Checkout discloses the 0% WishWed service fee, total amount, wish allocation, and wallet treatment before payment. It displays the provider’s current settlement estimate for payouts.
- Public wishlist pages must load in under 2.5 seconds on 4G mobile networks. Sensitive PII, bank data, and KYC documents require encryption in transit and at rest and role-based access control.

## Epic map

| ID | Epic | Outcome | OKRs | Priority | Source requirements |
|---|---|---|---|---|---|
| E01 | Couple setup and wishlist publishing | A couple can create a profile, build a wishlist within tier rules, and share a public page. | OKR-1 | P0 | FR-C01–C04 |
| E02 | Guest contribution and celebration | A guest can understand a wish, complete a contribution, and receive a personal digital follow-up. | OKR-2, OKR-5 | P0 | FR-G01–G07 |
| E03 | Funds, payouts, and operations | Confirmed funds are accounted for safely; couples can verify and withdraw; admins can resolve operational issues. | OKR-5, OKR-6 | P0 | FR-C05–C06, FR-A01–A03, payment rules in §§5 and 7 |
| E04 | Wedding Bundle and premium tools | A couple can buy and use the one-time bundle and its premium tools. | OKR-3, OKR-4 | P0 for bundle purchase/perks; P1 for wish merging | FR-C03, C07–C08; tier table §6 |

## Story and epic documents

- [E01 — Couple setup and wishlist publishing](epic-couple-wishlist.md)
- [E02 — Guest contribution and celebration](epic-guest-contribution.md)
- [E03 — Funds, payouts, and operations](epic-funds-operations.md)
- [E04 — Wedding Bundle and premium tools](epic-wedding-bundle.md)

Each story below an epic is a planning contract. Acceptance criteria derive from the source PRD and the settled MVP decisions in this initiative.

## Success measures

Use these as pilot hypotheses, measured across the first 30 days after each couple publishes. Report numerator, denominator, and raw count with each rate because the pilot is only 5–10 weddings. A contribution is successful only after server-verified payment confirmation.

| ID | Measure | Passable | Good | Excellent | Measurement |
|---|---|---:|---:|---:|---|
| OKR-1 | Couple activation | 40% | 60% | 75% | Couple accounts that publish at least one wish within 7 days of account creation ÷ couple accounts created. Events: `account.created`, `wishlist.published`. |
| OKR-2 | Guest contribution conversion | 2% | 5% | 8% | Unique first-party wishlist visitors who complete a confirmed contribution within 7 days of their first visit ÷ unique first-party wishlist visitors. Events: `wishlist.viewed`, `contribution.confirmed`. |
| OKR-3 | Free-to-Bundle upgrade | 5% | 10% | 15% | Free tier couples with at least one unique wishlist visitor who complete a Bundle purchase within the measurement window ÷ Free tier couples with at least one unique wishlist visitor. Events: `wishlist.viewed`, `bundle.purchase.confirmed`. |
| OKR-4 | Net take rate | ≥ -2% | ≥ 0% | ≥ 2% | `(Bundle + service + affiliate revenue - gateway fees - refunds) / gross contribution volume`, by wedding and cohort. The service fee is 0% in this pilot. |
| OKR-5 | Payment success | 85% | 90% | 95% | Server-confirmed successful payments ÷ payment attempts that reach a final success or failure status; report pending and abandoned counts separately. Events: `payment.attempt.finalized`, `payment.confirmed`. |
| OKR-6 | Payout reliability | 95% | 98% | 100% | Eligible withdrawal requests credited to the verified bank account by the provider estimate shown at request time ÷ eligible withdrawal requests. Reconcile every request; target zero ledger discrepancies unresolved more than one business day after the provider settlement event. Events: `withdrawal.requested`, `withdrawal.settled`, `ledger.discrepancy.resolved`. |
| — | Average contribution value | Baseline only | Baseline only | Baseline only | Mean and median confirmed contribution amount per transaction, with transaction count and distribution by payment method. Use this to set future suggested amounts; it is not a pilot ship gate. |

Use privacy-preserving first-party identifiers for visitor counts. Product analytics must not contain bank details, KYC documents, or raw payment credentials.

## Settled MVP decisions

| ID | Decision | Status |
|---|---|---|
| D-01 | Guest service fee is 0% for the closed pilot. WishWed absorbs provider processing fees; checkout states the 0% fee. Reconsider only after pilot conversion and margin results. | Settled |
| D-02 | Wedding Bundle pilot price is ₹499 one time, with the final payable total shown before purchase. | Settled |
| D-03 | Excess routing gives guests two choices: choose one other active wish, or use system routing. System routing fills eligible wishes in the couple’s displayed order, then sends any remainder to the WishWed Wallet view. If a guest-selected destination cannot take the full amount, the remainder goes to that wallet view. | Settled |
| D-04 | Cashfree Payments with Easy Split is the selected payment provider for the MVP. Couple accounts are onboarded as verified vendors; the WishWed Wallet view reflects unsettled balance in the provider’s vendor settlement flow. Withdrawals settle to the verified couple bank account. WishWed will not issue a separate stored-value wallet or hold funds outside the provider model. | Settled; provider onboarding and contract approval are release gates |
| D-05 | “Final Stretch Crew” applies to a successful contribution that moves a wish into or through its final 20% before it becomes fully funded. If the qualifying payment is reversed, its recognition is revoked and milestones are recalculated. | Settled |
| D-06 | Payout timing shown to couples comes from the provider’s current settlement estimate. The pilot payout reliability target is 98% by the date shown; 100% is the stretch target. Reconcile discrepancies within one business day. | Settled |
| D-07 | Manually closed wishes remain visible on the public page with a Manually Closed badge and no contribution action. | Settled |
| D-08 | Authorized operations admins review reports, may suspend a page that presents a credible fraud or policy concern, and record each action. Refunds go to the original payment method where supported; chargebacks follow the provider/network outcome. The ledger records adjustments and reopens a wish after a refund when the PRD’s conditions apply. WishWed absorbs unrecovered provider fees; contributors are not charged a service fee. | Settled |
| D-09 | Contributor public display uses the guest’s chosen name or Anonymous. The couple dashboard shows the payment record and chosen display name but not guest phone or email. Restricted operations staff can access payment-related contact details only when needed to resolve a support or dispute case. | Settled |
| D-10 | P1 group labels are Bride’s Squad, Groom’s Side, Friends, and Other. A split-gift link lets each guest make an independent contribution; it does not reserve funds or create a payment obligation until payment succeeds. | Settled |
| D-11 | Wish merge keeps the merged wish visible, closes the source wishes with links to the merged wish, combines targets and confirmed amounts, and preserves each contribution record. It is Bundle-only; Free creation slots are never restored by deletion or merge. | Settled |
| D-12 | Pilot targets and event definitions are the OKR bands and measurement rules above. Average contribution value is baseline-only. | Settled |

## Release gates

- Cashfree must approve WishWed’s operating model and the couple-as-vendor flow. The Cashfree Easy Split integration supports vendor splits, settlement reporting, refunds, and on-demand vendor settlement; availability and schedules depend on account approval and configuration.
- Compliance review must approve the wallet label and vendor-balance presentation. The wallet is a display of provider-held unsettled vendor funds, not a WishWed-issued payment instrument.
- Publish the actual provider settlement estimate, refund limits, and any applicable statutory/tax totals in checkout and withdrawal screens.

Provider references: [Cashfree Easy Split API overview](https://www.cashfree.com/docs/api-reference/payments/latest/split/easy-split-overview), [Cashfree payment methods](https://www.cashfree.com/payment-gateway-india/), and [RBI Master Direction on Payment Aggregators (2025)](https://www.rbi.org.in/Scripts/NotificationUser.aspx/Scripts/NotificationUser.aspx?Id=12896).

