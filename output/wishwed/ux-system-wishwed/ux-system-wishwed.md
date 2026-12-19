---
title: "WishWed System UX Design"
status: final
created: "2026-12-17"
updated: "2026-12-17"
sources:
  - "../../../input/wishwed_ux_strategy_document.md"
  - "../../../input/wishwed_product_requirements_document_prd.md"
  - "../initiative-wishwed.md"
companions:
  - DESIGN.md
  - EXPERIENCE.md
  - mockups/wishwed-ux-prototype.html
---

# WishWed System UX Design

## Design brief and foundation

WishWed needs a shared mobile-first experience for couples and guests, plus a clear desktop-friendly operations workspace. The system extends the supplied “Modern Indian Warmth” direction using warm paper surfaces, evergreen actions, expressive names, and plain financial language. It does not inherit an existing design system.

The requirements come from the [WishWed PRD](../../../input/wishwed_product_requirements_document_prd.md), the [corrected UX strategy](../../../input/wishwed_ux_strategy_document.md), and the [WishWed initiative decisions](../initiative-wishwed.md). The wallet is a view of provider-held unsettled vendor funds, not a WishWed-issued stored-value instrument.

## Visual identity and tokens

The system uses warm ivory, charcoal, evergreen, terracotta, and small marigold accents. It pairs a system sans-serif for controls and amounts with a restrained serif for couple names and keepsake headlines. Contrast against ivory is 14.87:1 for primary ink, 5.97:1 for muted ink, 7.69:1 for primary green, 5.99:1 for terracotta, and at least 5.97:1 for semantic status text. Token details live in [DESIGN.md](DESIGN.md).

## Information architecture

The product has three role-based areas:

- **Guest:** public couple page → wish details → contribution review → provider checkout → confirmation, note, and keepsake.
- **Couple:** account/profile → wishes and publishing → dashboard and wallet view → KYC and withdrawals → Bundle tools.
- **Operations:** moderation queue → couple/page review; payment ledger → settlement, refund, dispute, and payout records.

Mobile public pages use a single-column layout. Couple tools become a compact dashboard with a bottom navigation on narrow screens and a left navigation on wide screens. Operations uses a responsive table that becomes labeled transaction cards on narrow screens. Full routes and entry points live in [EXPERIENCE.md#information-architecture](EXPERIENCE.md#information-architecture).

## Component and state patterns

Shared components include the primary and secondary actions, wish card, progress indicator, contribution amount field, overflow-routing choice, money summary, status badge, confirmation panel, and dashboard metric card. Each combines an icon or text label with state color. Payment and wallet states never rely on color alone.

Every surface defines loading, empty, validation, payment-pending, payment-failed, offline, stale-data, and permission states in [EXPERIENCE.md#state-patterns](EXPERIENCE.md#state-patterns).

## Interaction and accessibility

Use a 48×48 CSS-pixel minimum target on mobile, visible keyboard focus, logical reading order, and live announcements for payment and progress changes. Body text and rupee amounts meet at least 4.5:1 contrast. Keep error copy beside the field or action it explains. Use reduced-motion-safe transitions; do not show celebratory animation before server-confirmed payment success.

## Key system flows

The core journeys cover couple setup and publishing (E01-S01–S03), account-free guest contribution and overflow routing (E02-S01–S05), payment verification and payout (E03-S01–S03), and bundle purchase and premium tools (E04-S01–S03). Operations staff also moderate pages and reconcile refunds or disputes (E03-S04–S05). The detailed flows, content, and recovery paths are in [EXPERIENCE.md#key-flows](EXPERIENCE.md#key-flows).

## Artifacts and handoffs

- [DESIGN.md](DESIGN.md) is the token and component visual contract.
- [EXPERIENCE.md](EXPERIENCE.md) is the shared IA, interaction, states, accessibility, and journey contract. It links the [E01](epics/epic-couple-wishlist/ux-epic-couple-wishlist/ux-epic-couple-wishlist.md), [E02](epics/epic-guest-contribution/ux-epic-guest-contribution/ux-epic-guest-contribution.md), [E03](epics/epic-funds-operations/ux-epic-funds-operations/ux-epic-funds-operations.md), and [E04](epics/epic-wedding-bundle/ux-epic-wedding-bundle/ux-epic-wedding-bundle.md) epic-level UX contracts.
- [Clickable UX prototype](mockups/wishwed-ux-prototype.html) covers representative public guest, overflow, keepsake, couple dashboard, and operations surfaces. Epic contracts specify the additional editor, KYC, Bundle, merge, and P1 group contribution screens. Prototype payment actions are simulated and do not contact a provider.

DESIGN.md and EXPERIENCE.md take precedence over prototype details if they differ. Use the prototype to review direction and task flow, not as production code.

## Open questions

None. Cashfree onboarding approval and compliance approval of the provider-held wallet presentation are release gates recorded in the initiative, not unresolved UX decisions.
