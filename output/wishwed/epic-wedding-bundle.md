---
title: "E04 — Wedding Bundle and Premium Tools"
status: draft
parent: "initiative-wishwed.md"
source: "../../input/wishwed_product_requirements_document_prd.md"
---

# E04 — Wedding Bundle and Premium Tools

## Outcome and boundary

Couples can understand and purchase the one-time ₹499 pilot Wedding Bundle and then use its premium benefits. No merchant marketplace or brand collaboration is part of this epic.

## Stories and acceptance criteria

### E04-S01 — See the upgrade offer at a bundle trigger

As a Free tier couple, I want to understand the Wedding Bundle before upgrading so I can decide whether its benefits are worth the price.

- **AC1:** Given a Free tier couple attempts to create a fifth wish or access a bundle-only feature, when the action is blocked, then the system explains the applicable bundle benefit and presents the upgrade option.
- **AC2:** Given an upgrade offer is shown, when the couple reviews it, then the one-time price and included benefits are visible before payment.
- **AC3:** Given the bundle price has not been configured, when a couple reaches the offer, then checkout cannot charge an unspecified amount.

Source: FR-C03, FR-C07, tier table §6, and D-02.

### E04-S02 — Purchase the Wedding Bundle

As a couple, I want to pay once for the Wedding Bundle so the premium entitlements are available to us.

- **AC1:** Given an active bundle offer with a configured price, when the couple completes successful payment, then the system records the purchase and unlocks the included entitlements.
- **AC2:** Given bundle checkout is pending or failed, when the couple returns to the dashboard, then bundle-only features remain locked and the purchase is not shown as complete.
- **AC3:** Given a duplicate successful purchase callback, when the system processes it, then the purchase is not duplicated and entitlements remain consistent.
- **AC4:** Given a Bundle purchase succeeds, when the couple creates wishes, then the Free tier four-wish creation limit no longer blocks creation.

Source: FR-C07, payment reliability rules in §7, and D-02.

### E04-S03 — Use bundle sharing and thank-you tools

As a Bundle couple, I want premium page styling and shareable thank-you assets so our wedding page feels personal.

- **AC1:** Given a couple owns the Bundle, when they customize the page, then they can select an available custom wedding theme and styling options.
- **AC2:** Given a Bundle couple prepares invitations, when they request a sharing asset, then the system generates a custom QR code and shareable invite card linked to their public wishlist.
- **AC3:** Given a Bundle couple customizes the public page, when they configure its presentation, then they can use available couple styling and countdowns.
- **AC4:** Given contributions and notes exist, when the couple uses the thank-you tools, then the system provides branded digital keepsake cards, thank-you tools, and message export, including CSV.
- **AC5:** Given a Free tier couple attempts to use a bundle-only tool, when access is checked, then the system does not grant the premium entitlement.

Source: FR-C07 and tier table §6.

### E04-S04 — Merge wishes (P1)

As a Bundle couple, I want to merge two wishes so guests can contribute toward one combined goal without losing contribution history.

- **AC1:** Given two wishes are Available or In Progress, when the Bundle couple merges them, then the resulting wish has the combined target and confirmed contribution amount.
- **AC2:** Given contributions are merged, when the couple or an authorized admin views the record, then the original contributor records remain traceable.
- **AC3:** Given two wishes are merged, when guests view the wishlist, then the merged wish is visible and each source wish is marked closed with a link to the merged wish.
- **AC4:** Given either wish is Fully Funded or Manually Closed, when the couple attempts to merge it, then the system blocks the operation.
- **AC5:** Given a wish is deleted or merged, when creation allowance is recalculated, then no Free tier creation slot is restored.

Source: FR-C08, FR-C03, and D-11.

