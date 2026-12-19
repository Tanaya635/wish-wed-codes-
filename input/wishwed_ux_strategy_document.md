# WishWed UX Strategy

| Document detail | Value |
|---|---|
| Product | WishWed — India-first wedding wishlist and contribution platform |
| Version | 1.1, aligned to the WishWed MVP PRD and settled MVP decisions |
| Primary source | [WishWed product requirements](wishwed_product_requirements_document_prd.md) |
| Product decision source | [WishWed initiative decisions](../output/wishwed/initiative-wishwed.md) |
| Purpose | Define the experience principles, key journeys, design system, and validation plan for the MVP. |

## 1. Design thesis

WishWed helps couples receive gifts they value while giving guests a clear, personal way to contribute. The experience should feel celebratory in the wishlist and keepsake moments, and calm and exact wherever money, identity, or payout status is involved.

**Design promise:** Make it easy to give with warmth and easy to understand where every rupee goes.

The MVP serves three audiences: couples creating and managing a wishlist, guests contributing without an account, and operations staff resolving payment or content issues. The mobile public page is the primary guest entry point because couples share it through messaging and social channels. The product also needs accessible desktop layouts for couple and admin tasks.

## 2. Experience principles

1. **Start with the couple’s wishes.** Show the couple’s welcome, published wishes, progress, and clear next actions before product promotion.
2. **Keep guest checkout account-free.** A guest can browse, choose an amount, pay, and leave an optional note without creating a WishWed account.
3. **Make every amount legible before payment.** Show the wish contribution, 0% WishWed service fee, total, and any overflow allocation before the guest starts payment.
4. **Explain money states in plain language.** Distinguish confirmed gifts, provider settlement in progress, funds ready to withdraw, and the couple’s wallet balance.
5. **Treat payment status as a system fact.** Pending and failed payments never look successful. Only server-verified payments update progress or unlock keepsakes and milestones.
6. **Offer overflow choices without surprise.** When a gift is above a wish’s remaining amount, guests can pick another active wish or let the system route across active wishes in the couple’s displayed order. Any remainder the chosen route cannot allocate goes to the couple’s WishWed Wallet view.
7. **Make the Free tier feel complete.** Show the four-wish allowance clearly and present the ₹499 Wedding Bundle at relevant upgrade moments without interrupting guest gifting.
8. **Use celebration with restraint.** Keep milestone and keepsake moments warm, brief, and easy to share. Keep finance and account screens quiet and precise.

## 3. Key experience flows

### 3.1 Guest: discover, contribute, and share

1. The guest opens a public link without signing in and sees the couple’s names, wedding date, welcome message, and published wishes.
2. Each wish shows its target, confirmed amount, remaining amount, and text status: Available, In Progress, Fully Funded, or Manually Closed.
3. The guest chooses a suggested or custom amount. The guest can exceed the selected wish’s remaining balance.
4. When there is an excess, checkout offers two choices: **Choose a wish** or **Let WishWed route it**. The first choice lists other active wishes. The second fills eligible active wishes in the couple’s displayed order. Any remainder is shown as going to the couple’s WishWed Wallet view.
5. The review shows allocation by wish, 0% WishWed service fee, total payable, and a plain-language explanation of the wallet remainder before payment.
6. The guest pays through the configured provider using UPI, cards, or net banking. A pending or failed result is clearly labeled and does not change wish progress.
7. After server-verified success, the guest can leave an optional prompted note, choose public display as Anonymous, and download or share a keepsake.
8. A confirmed contribution that moves a wish into or through its final 20% earns the Final Stretch Crew badge. A 50% or 100% update appears when the couple has provided one.

### 3.2 Couple: set up and publish

1. The couple verifies an email or phone using OTP, then adds names, wedding date, cover image, and welcome message.
2. The couple creates and publishes wishes. The Free tier shows a calm “X of 4 wishes created” counter; deleting a wish does not restore a slot.
3. At a fifth wish or a bundle-only feature, the couple sees a clear ₹499 one-time offer and the included benefits. The guest-facing wishlist and existing gifts remain available without an upgrade.
4. The couple previews the public page, copies its link, and shares it.

### 3.3 Couple: track and withdraw funds

1. The dashboard separates **Total gifted**, **Pending settlement**, **Ready to withdraw**, and **WishWed Wallet**.
2. Wish progress and contributor notes are visible. Public anonymity is preserved; the couple dashboard does not reveal guest phone or email.
3. The couple completes provider-required KYC and bank verification. A clear status tracker explains any missing step.
4. The couple requests withdrawal of eligible settled funds. The interface shows the provider’s current settlement estimate and updates status as the provider reports it.

### 3.4 Operations: moderate and reconcile

1. An authorized operator reviews reported pages, payment events, settlements, refunds, disputes, and payouts in separate, searchable work areas.
2. Each action shows the source transaction or report, current provider status, and a clear next step.
3. Refunds use the original payment method where supported. A refund is not complete until the provider confirms it. Adjustments and moderation actions retain an audit record.

## 4. Visual direction

Use a warm ivory canvas, evergreen actions, charcoal text, and restrained terracotta and marigold accents. The wishlist should feel like considered wedding stationery; amount entry and payouts should feel like clear, dependable financial tools. Avoid neon colors, ornamental gradients, confetti that blocks content, and saturated pink as a default wedding shorthand.

Use a readable sans-serif for all controls and rupee values, and a restrained serif display face for couple names and keepsake headlines. Keep the entire guest contribution path comfortable on a narrow phone screen. Use Indian number formatting and the rupee symbol consistently.

## 5. Product rules reflected in UX

- **Service fee:** 0% WishWed service fee during the closed pilot. WishWed absorbs provider processing fees. Do not present provider processing costs as a guest surcharge.
- **Overflow:** show the two routing choices and full allocation before payment; system routing follows the couple’s displayed wish order; any unallocated amount appears in the couple’s WishWed Wallet view.
- **Wallet meaning:** the WishWed Wallet is a display of unsettled provider-held vendor funds. It is not an independent stored-value wallet issued or held by WishWed.
- **Bundle:** ₹499 one-time pilot price. State premium entitlements before purchase and unlock them only after verified purchase success.
- **Closed wishes:** keep them on the public page with a Manually Closed badge and no contribution action.
- **Privacy:** guests do not see other guests’ private information. Anonymous display hides a guest’s identity on public surfaces. The couple dashboard omits guest contact details.
- **Reversals:** after a confirmed refund or chargeback, recalculate progress, reopen a wish when the product rules require it, and remove recognition tied to the reversed contribution.

## 6. Accessibility and content

The product baseline is the supplied strategy’s 4.5:1 contrast for body text and amount labels, at least 48×48 CSS-pixel touch targets on mobile, and text labels on every status indicator. Keep reading order logical, controls keyboard-operable, focus visible, and important state changes announced to assistive technology. Never communicate state by color alone.

Use short, respectful language. Prefer “Choose a wish,” “Gift amount,” “Payment pending,” and “Ready to withdraw.” Avoid payment jargon, pressure copy, shame around the Free tier, and claims that funds are available before provider settlement.

## 7. Validation plan

Run short, moderated tasks with couples and guests across age groups before the closed pilot. Observe whether participants can:

- identify wish progress and choose an amount;
- understand the two overflow-routing choices and where any unallocated money goes;
- distinguish pending payment from confirmed payment;
- explain Total gifted, Pending settlement, Ready to withdraw, and WishWed Wallet in their own words;
- publish a first wish, understand the four-wish limit, and describe the ₹499 Bundle;
- complete a note and keepsake flow without exposing an anonymous guest’s identity.

Record completion, errors, time, and participant comments. Use the pilot KPI bands in the initiative as directional targets; do not treat the original strategy’s “under 60 seconds” or “under 3 minutes” statements as validated product requirements.

## 8. Design artifacts

The shared visual and interaction contract lives in [DESIGN.md](../output/wishwed/ux-system-wishwed/DESIGN.md) and [EXPERIENCE.md](../output/wishwed/ux-system-wishwed/EXPERIENCE.md). A clickable screen prototype is provided at [WishWed UX prototype](../output/wishwed/ux-system-wishwed/mockups/wishwed-ux-prototype.html).
