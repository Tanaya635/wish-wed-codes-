---
name: WishWed Experience
description: Cross-epic information architecture, journeys, state behavior, accessibility, and UI language for WishWed.
status: final
updated: "2026-12-17"
sources:
  - "../../../input/wishwed_product_requirements_document_prd.md"
  - "../../../input/wishwed_ux_strategy_document.md"
  - "../initiative-wishwed.md"
design: DESIGN.md
---

## Information architecture

### Guest surfaces

| Surface | Entry | Purpose | Stories / PRD |
|---|---|---|---|
| Public wishlist | Shared link, QR, or invite | Couple story, wishes, progress, contribution actions | E01-S03; E02-S01; FR-C04, FR-G01 |
| Wish contribution | Wish card action | Choose amount, route overflow, review full allocation and total | E02-S02; FR-G02 |
| Provider payment handoff | Checkout review | Complete UPI, card, or net banking payment | E02-S03; FR-G03 |
| Payment result | Provider return / status refresh | Show confirmed, pending, or failed state accurately | E02-S03; E03-S01; FR-G03 |
| Note and keepsake | Confirmed payment result | Optional prompted message, anonymous display, share or download | E02-S04; FR-G05, FR-G06 |
| Milestone detail | Public wish page / confirmation | Final Stretch Crew recognition and couple milestone note | E02-S05; FR-G07 |
| Group chip-in | Wish share action (P1) | Group tag and independent friend contributions | E02-S06; FR-G08 |

### Couple surfaces

| Surface | Entry | Purpose | Stories / PRD |
|---|---|---|---|
| Sign in and profile setup | Account entry | OTP sign-in and wedding profile | E01-S01; FR-C01 |
| Wishlist editor | Couple dashboard | Create, edit, publish, and close wishes; show Free slots | E01-S02; FR-C02, FR-C03 |
| Public page preview and sharing | Publish flow | Verify page and copy/share URL | E01-S03; FR-C04 |
| Contribution dashboard | Couple home | Gift totals, wish progress, contributor notes, settlement states | E03-S02; FR-C05 |
| KYC and bank verification | Payout setup | Explain required information and verification status | E03-S03; FR-C06 |
| Withdrawal and wallet | Dashboard | Request eligible payout and see provider estimate/status | E03-S03; D-03, D-04, D-06 |
| Bundle offer and tools | Fifth wish or premium feature | Explain ₹499 offer, entitlements, purchase, QR/invite, themes, thank-you tools | E04-S01–S03; FR-C07 |
| Wish merge (P1) | Wish editor | Merge two eligible wishes and preserve history | E04-S04; FR-C08 |

### Operations surfaces

| Surface | Entry | Purpose | Stories / PRD |
|---|---|---|---|
| Moderation queue and page review | Operations navigation | Review reports and suspend violating pages | E03-S05; FR-A01 |
| Payment and settlement ledger | Operations navigation | Trace payment intents, webhooks, fees, settlements, payouts | E03-S04; FR-A02 |
| Refund and dispute detail | Ledger transaction | Initiate/refine refund state, track chargeback, audit adjustments | E03-S04; FR-A03 |

### Navigation and responsive behavior

- Public wishlist pages have no app navigation, signup banner, or install prompt. The couple’s story and first wish begin the page.
- Couple tools use a mobile top bar and bottom navigation for **Home**, **Wishes**, and **Profile**. Wide layouts use a left rail with **Overview**, **Wishes**, **Gifts & payouts**, and **Profile**.
- Operations uses **Reports**, **Payments**, and **Payouts**. A selected row opens details without losing filters or search context.
- At widths below 640px, use one-column cards and bottom sheets. From 640–959px, use wider cards and two-column dashboard summaries where readable. At 960px and above, use full navigation and responsive data tables.

## Epic UX contracts

The shared system rules above apply to every epic. These contracts add each epic’s screen inventory, task flows, edge states, and story mapping:

- [E01 — Couple setup and wishlist publishing](epics/epic-couple-wishlist/ux-epic-couple-wishlist/ux-epic-couple-wishlist.md) with [experience details](epics/epic-couple-wishlist/ux-epic-couple-wishlist/EXPERIENCE.md).
- [E02 — Guest contribution and celebration](epics/epic-guest-contribution/ux-epic-guest-contribution/ux-epic-guest-contribution.md) with [experience details](epics/epic-guest-contribution/ux-epic-guest-contribution/EXPERIENCE.md).
- [E03 — Funds, payouts, and operations](epics/epic-funds-operations/ux-epic-funds-operations/ux-epic-funds-operations.md) with [experience details](epics/epic-funds-operations/ux-epic-funds-operations/EXPERIENCE.md).
- [E04 — Wedding Bundle and premium tools](epics/epic-wedding-bundle/ux-epic-wedding-bundle/ux-epic-wedding-bundle.md) with [experience details](epics/epic-wedding-bundle/ux-epic-wedding-bundle/EXPERIENCE.md).

## Component patterns

- **Wish card:** title, optional image, one-sentence description, target, confirmed collected amount, remaining amount, status label, progress text/bar, and one action. Fully Funded and Manually Closed states replace the action with explanatory text.
- **Progress:** display exact rupee values in text. Do not rely on bar length for comprehension. Cap the bar visually at 100%.
- **Contribution amount:** use quick amounts and a custom numeric field. A value above the selected wish’s remaining amount opens the overflow choices. Changing the value recalculates the allocation immediately.
- **Overflow routing:** two radio-card choices. “Choose a wish” offers other active wishes with remaining amounts. “Let WishWed route it” fills active wishes in their displayed order. Show the complete allocation and the wallet remainder before payment.
- **Money states:** `Confirmed` means server-verified payment. `Pending settlement` means confirmed but not yet settled by the provider. `Ready to withdraw` means eligible and settled. `WishWed Wallet` displays unallocated funds in the provider’s unsettled vendor balance. Never combine these states.
- **Status badge:** always pair color with status text and, where helpful, a simple icon. Use the shared semantic tokens in `DESIGN.md`.
- **Payment actions:** disable duplicate taps while a request is in flight. Show status and a transaction reference when available. Do not issue a success keepake until server-confirmed.
- **KYC form:** request only provider-required fields, explain why each is needed, mask bank details after entry, and show progress without echoing sensitive values.
- **Operations rows:** include state text, timestamp, amount, provider reference, and next action. Details and audit history remain available to authorized roles.

## State patterns

| State | Guest page / checkout | Couple / payout | Operations |
|---|---|---|---|
| Loading | Preserve the couple header; show labeled card placeholders and “Loading wishes.” | Skeleton summary cards; keep navigation stable. | Keep filters visible; show a table loading state. |
| Empty | Explain that the couple has not published a wish, or show a closed/funded state. | First-wish prompt; empty gifts and wallet show ₹0 without implying failure. | “No reports/payments match these filters” with a clear reset action. |
| Validation | Place message beside the amount; focus the field; keep entered value. | Explain missing profile/KYC fields and link to the required step. | Prevent invalid state changes and name the missing permission or reason. |
| Payment pending | Show “Payment pending — we haven’t added this gift yet.” Allow safe status refresh; no keepsake or badge. | Show pending settlement separately from confirmed and withdrawable values. | Keep event in pending state; do not book a success balance. |
| Payment failure | Say “Payment wasn’t confirmed. No gift has been added.” Offer retry with same amount or return to wishes. | Do not change totals; show provider reference when available. | Preserve failure reason/provider code for authorized staff. |
| Offline / provider unavailable | Keep the wish visible; say checkout is temporarily unavailable and preserve the selection. | Do not accept payout requests that cannot be submitted; preserve form inputs. | Queue only safe read operations; do not represent unsent actions as complete. |
| Stale / concurrent data | Refresh wish status before payment. If full or closed, stop the original contribution and recalculate the guest-selected route or wallet remainder. | Refresh balances after provider events; show last updated time when stale. | Warn when provider and local ledger states differ; require reconciliation. |
| Permission denied | Never expose private finance or contact data. | Explain which verified role/account action is required. | Hide sensitive fields and record denied attempts where required. |
| Refund / reversal | Show the payment as reversed only after provider confirmation; remove related milestone recognition. | Recalculate contribution, wallet, and payout values; mark any resulting balance issue. | Preserve original event and linked adjustment; never overwrite the ledger history. |

## Accessibility floor

- Body copy and rupee values meet the strategy’s 4.5:1 contrast target. The chosen semantic foreground colors are checked against the light surfaces in `DESIGN.md`.
- Mobile controls have a 48×48 CSS-pixel minimum touch area. Give amount chips enough spacing to avoid accidental taps.
- All controls have visible labels; placeholders do not replace labels. Focus order follows reading order, focus is visible, and every action works with keyboard input.
- Announce payment status, overflow allocation changes, and progress changes through a polite live region. Move focus to blocking errors when needed.
- Status always has text, not color alone. Do not rely on animation, hover, or sound.
- Respect reduced-motion preferences. Celebration motion is short and non-blocking; no motion plays before verified payment success.
- Provide alt text for meaningful cover images; decorative imagery uses empty alt text. Keep text readable over any image overlay.

## Key flows

### Couple publishes the first wishlist (E01-S01–S03)

1. The couple enters email or phone and completes OTP verification.
2. The profile step collects names, wedding date, cover image, and welcome note; required fields are distinguished from optional ones.
3. The couple creates the first wish using a short form with optional image, description, and external link.
4. A preview shows the public page at mobile width. The couple publishes and receives a copy/share link.
5. The dashboard shows **1 of 4 wishes created** and an empty settlement view without implying gifts have arrived.
6. If a profile or image cannot save, preserve text entries, identify the failed field, and allow retry.

### Guest contributes with overflow (E02-S01–S05, E03-S01)

1. The guest opens the public link without signing in and sees the couple story and wish progress.
2. The guest selects a wish and enters an amount. If it exceeds the remaining amount, checkout explains the overflow and offers **Choose a wish** or **Let WishWed route it**.
3. With **Choose a wish**, the guest selects an active destination. If the destination lacks capacity, the remainder is allocated to the couple’s WishWed Wallet view. With **Let WishWed route it**, the system fills other active wishes in the couple’s displayed order, then puts any remainder in the wallet view.
4. Checkout shows the allocation per wish, wallet remainder, 0% WishWed service fee, and total payable. The guest chooses UPI, card, or net banking through the provider.
5. If the provider reports pending or failure, show the corresponding state; do not update confirmed progress or issue a keepsake.
6. After server-confirmed success, display a receipt and optional prompted note. The guest can choose Anonymous and share or download the keepsake.
7. If another payment fills the wish during checkout, recalculate the allocation against current active-wish capacity using the same routing choice. Show the final confirmed allocation in the result. If routing cannot allocate all excess, credit the remainder to the provider-settled wallet view.

### Couple checks funds and requests withdrawal (E03-S02–S03)

1. The dashboard separates total gifts, pending settlement, ready-to-withdraw funds, and wallet balance.
2. A couple with incomplete KYC sees the missing verification step and can resume it. The dashboard masks bank data.
3. A verified couple requests an eligible settled payout. The review shows amount, destination account ending, and provider estimate.
4. After submission, the couple sees a pending state and later the provider-confirmed status. A failure retains the request and offers the next safe action.

### Couple reviews and buys the Bundle (E04-S01–S03)

1. At the fifth wish or a Bundle-only tool, show a non-blocking offer with ₹499 one-time price and included benefits.
2. The couple can dismiss the offer and continue managing existing wishes and guest contributions.
3. Before purchase, show the final total and terms. Do not unlock perks for a pending or failed payment.
4. After server-verified purchase success, unlock themes, extra wish creation, QR/invite assets, keepsake export, thank-you studio, and priority payout tracking.

### Operations reviews a payment or report (E03-S04–S05)

1. An authorized admin opens the payment or report queue and filters by state, date, or reference.
2. The detail view shows provider status, contribution allocation, settlement/payout links, and prior audit actions.
3. A refund action states the amount and destination before submission. The ledger changes to refunded only after provider confirmation.
4. A moderation action states what will happen to the public page. On suspension, guests cannot contribute. The system records actor, time, reason, and page state.

## Tone of voice

Warm, calm, and direct. Keep celebration for confirmed gifts and milestones. Use plain verbs and short sentences. Avoid pressure, fintech jargon, and language that suggests a payment succeeded before confirmation.

| Use | Avoid |
|---|---|
| “Choose a wish for the extra ₹4,000” | “Resolve overflow allocation” |
| “WishWed can route the extra amount to active wishes in this order.” | “Auto-route surplus to your wallet.” |
| “Payment pending — we haven’t added this gift yet.” | “Success! We’re still verifying your payment.” |
| “₹3,000 will go to the couple’s WishWed Wallet.” | “Funds are held in our wallet.” |
| “Ready to withdraw” | “Available balance” without explaining settlement state |
| “Wedding Bundle · ₹499 one time” | “Unlock your dream wedding today!” |

## Privacy and trust

Guests do not create accounts to contribute. Public pages show no bank, KYC, phone, or email data. Anonymous notes display as Anonymous; the couple dashboard shows the selected display name and transaction amount, not guest contact details. Restrict payment contact data to operations staff who need it for support or dispute handling. Never put personal or bank data in analytics events.

The WishWed Wallet label is reserved for the couple’s display of provider-held unsettled vendor funds. Do not describe it as a standalone wallet, stored value, or an amount held by WishWed. Any wallet balance follows the provider’s approved vendor settlement and withdrawal path.
