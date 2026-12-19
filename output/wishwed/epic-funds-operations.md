---
title: "E03 — Funds, Payouts, and Operations"
status: draft
parent: "initiative-wishwed.md"
source: "../../input/wishwed_product_requirements_document_prd.md"
---

# E03 — Funds, Payouts, and Operations

## Outcome and boundary

Confirmed transactions are accounted for exactly once, couples can verify their identity and bank details and request withdrawals of settled funds, and authorized admins can resolve payment and page issues with an audit trail. Cashfree Easy Split is the selected provider; the WishWed Wallet is a display of provider-held unsettled vendor funds, not a separate stored-value wallet.

## Stories and acceptance criteria

### E03-S01 — Apply payment confirmations safely

As the platform, I want verified payment events to update balances exactly once so wish totals remain trustworthy.

- **AC1:** Given a gateway callback, when the server cannot verify it as a successful payment, then it does not update confirmed contribution totals.
- **AC2:** Given the same successful gateway event is delivered more than once, when the system processes each delivery, then it records one contribution and changes the balance once.
- **AC3:** Given simultaneous successful payments compete for a wish’s remaining target, when the system applies them, then transaction-safe processing prevents the confirmed balance from exceeding the target, routes excess according to the guest’s selected routing choice, and credits any unallocated remainder to the couple’s wallet.
- **AC4:** Given a payment remains pending or fails, when the system processes its event, then it does not increment the confirmed total or issue success-only effects.

Source: FR-G03, FR-G04, §§5.2 and 7.

### E03-S02 — View contribution and payout balances

As a couple, I want to see collected, pending, and withdrawable funds so I understand what is available.

- **AC1:** Given a couple has payment activity, when they open the dashboard, then it shows total collected, pending settlement, available-to-withdraw balance, wish-level progress, contributor list, and submitted notes.
- **AC2:** Given excess funds were not allocatable to active wishes, when the couple opens the dashboard, then it shows the amount credited to their wallet and whether that balance is settled or pending.
- **AC3:** Given a guest contributed anonymously, when the couple views the record, then public anonymity is respected and guest contact data is available only if permitted by the product’s privacy policy and access controls.
- **AC4:** Given a payout changes state, when the dashboard refreshes, then it shows the current payout status.
- **AC5:** Given the couple owns the Bundle, when they view payout status, then the dashboard marks the account for the Bundle’s priority payout tracking.

Source: FR-C05 and D-09. Only restricted operations staff can access payment contact details for support or dispute handling.

### E03-S03 — Verify KYC and request a withdrawal

As a couple, I want to verify my identity and bank details and request settled funds so I can receive the gifts.

- **AC1:** Given a couple submits required KYC and bank information, when the provider returns a verification result, then the system records and displays the verification status.
- **AC2:** Given a couple has verified details and an available settled balance, when they request a withdrawal, then the system submits only the eligible amount through the approved provider flow.
- **AC3:** Given a withdrawal is submitted, when its status changes, then the couple can see whether it is pending, settled, failed, or otherwise unresolved.
- **AC4:** Given the couple is unverified or funds are not settled, when they request a withdrawal, then the system blocks the ineligible request and explains why.
- **AC5:** Given bank or KYC data is stored or transmitted, when the system handles it, then it encrypts the data at rest and in transit and restricts access by role.
- **AC6:** Given the couple has an eligible settled wallet balance, when they request a withdrawal, then the system includes that balance in the withdrawal amount and reports its payout status.

Source: FR-C06 and compliance requirements in §7. Provider estimates are displayed; the pilot on-time target is 100% against the date shown (D-06).

### E03-S04 — Reconcile transactions and manage refunds or disputes

As an operations admin, I want a ledger and refund workflow so payment discrepancies can be resolved and audited.

- **AC1:** Given a payment, fee, settlement, payout, refund, or gateway webhook is processed, when an authorized admin views the ledger, then the transaction and its status are traceable.
- **AC2:** Given a refund or chargeback is approved, when the admin processes it, then the system records the adjustment, updates the wish balance, and retains an audit record of the action.
- **AC3:** Given a refund reduces a fully funded wish below target, when the adjustment is applied, then the wish reopens to In Progress unless the couple has withdrawn the funds or manually closed the wish.
- **AC4:** Given a contribution refund is approved, when the payment provider confirms the refund, then the guest receives the full contribution amount through the original payment method; if the provider rejects the refund, the transaction remains an unresolved exception and operations contacts the guest with its status. WishWed absorbs unrecovered provider fees.

Source: FR-A02, FR-A03, §5.2, and D-01, D-04, D-08.

### E03-S05 — Moderate reported pages

As an operations admin, I want to review reports and suspend violating pages so guests are protected from fraudulent or prohibited content.

- **AC1:** Given a page is reported, when an authorized admin opens the moderation queue, then the admin can review its profile and reported content.
- **AC2:** Given an admin suspends a page, when a guest opens its public link, then the page does not accept contributions.
- **AC3:** Given an admin takes a moderation action, when the action is saved, then the system records who acted, when, and the resulting page status.

Source: FR-A01 and D-08.

