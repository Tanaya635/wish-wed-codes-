---
title: "E04 UX â€” Wedding Bundle and Premium Tools"
status: final
updated: "2026-12-17"
sources:
  - "../../../../epic-wedding-bundle.md"
  - "../../../../initiative-wishwed.md"
  - "../../../DESIGN.md"
  - "../../../EXPERIENCE.md"
companions:
  - EXPERIENCE.md
---

# E04 UX â€” Wedding Bundle and Premium Tools

## Context and inherited system

This epic designs the â‚¹499 one-time pilot Bundle offer, verified purchase, premium tools, and P1 wish merging. It inherits [DESIGN.md](../../../DESIGN.md) and [EXPERIENCE.md](../../../EXPERIENCE.md). The offer must not block guest contributions or access to existing couple funds.

## Screens and IA

| Surface | Reached from | Purpose | Story / requirement |
|---|---|---|---|
| Bundle offer | Fifth wish or premium feature | Explain â‚¹499 and benefits | E04-S01 / FR-C03, C07 |
| Purchase review | Offer CTA | Show final payable total and one-time terms | E04-S02 / FR-C07 |
| Purchase result | Provider return | Unlock only after server-confirmed success | E04-S02 / FR-C07 |
| Theme picker | Page customization | Preview and select available wedding themes | E04-S03 / FR-C07 |
| Share assets | Invite/QR action | Generate public-link QR and invite card | E04-S03 / FR-C07 |
| Thank-you studio | Contributions and notes | Review/export messages and keepsakes | E04-S03 / FR-C07 |
| Wish merge review | Select two wishes | Preview target, progress, records, and source-link outcome | E04-S04 / FR-C08 |

## Flows and journeys

### Upgrade by choice

1. A fifth-wish attempt or Bundle-only action opens an inline offer or dialog without replacing the couple dashboard.
2. Show â‚¹499 one time and a concise list: extra/unlimited wish creation, themes/couple styling/countdown, QR and invite card, branded keepsakes, message/CSV export, thank-you tools, and priority payout tracking.
3. Existing guest page, wishes, and payout actions remain accessible if dismissed.
4. Purchase review shows the final total and benefits. Pending/failed purchase leaves Bundle tools locked.
5. Server-confirmed success unlocks entitlements and returns to the action the couple originally chose.

### Create sharing/thank-you assets

The couple previews theme, QR/invite, or keepsake export before download. Generated codes point to the current public wishlist. If the page is unpublished, explain that the link is not live and offer to publish first.

### Merge two wishes (P1)

1. Select two Available or In Progress wishes.
2. Review combined target, confirmed contributions, contributor history, and the merged wish title/details.
3. Confirm merge. The merged wish remains visible; source wishes close and link to the merged wish. Contributor records remain traceable.
4. Fully Funded or Manually Closed wishes cannot be selected. No merge restores Free tier slots.

## States and edge cases

| Surface | State | Treatment |
|---|---|---|
| Offer | Dismissed | Return to original task; existing product remains usable. |
| Offer | Price unavailable | Do not start purchase with a missing amount. |
| Purchase | Pending/failed | Keep entitlements locked; provide retry/status. |
| Purchase | Duplicate callback | Show one purchase and one entitlement set. |
| Theme | Preview unavailable | Keep standard page active; allow retry. |
| Share asset | Unpublished page | Explain link isnâ€™t live; offer publish action. |
| Export | No messages | Explain there is nothing to export yet. |
| Merge | Ineligible wish selected | Explain only Available or In Progress wishes can merge. |
| Merge | Concurrent payment changes amount | Refresh values before confirmation and show the current total. |
| Merge | Confirmed | Show merged wish and links from closed source wishes. |

## Component and visual deltas

No global tokens. The offer is a calm value card rather than a blocking upsell. Compare before/after wish values in a confirmation sheet. Preview generated assets in their destination aspect ratio. Keep purchase and merge dialogs one level deep.

## Microcopy and accessibility

Use â€œWedding Bundle Â· â‚¹499 one time,â€ â€œPreview your theme,â€ â€œCreate invite card,â€ â€œExport messages,â€ and â€œMerge wishes.â€ Avoid countdown pressure and implied scarcity. Clearly state what is unlocked after purchase. Before merge, read out both wish names, combined target, and combined confirmed amount. Dialog focus is trapped and returns to the triggering control on close.

## Mockups and visual references

The shared [interactive prototype](../../../mockups/wishwed-ux-prototype.html) shows the offer card; purchase, theme, export, and merge flow contracts are specified here.

## System impact and deferred

None. P1 merge uses the shared wish card, status, and confirmation patterns.

## Open questions

None.

