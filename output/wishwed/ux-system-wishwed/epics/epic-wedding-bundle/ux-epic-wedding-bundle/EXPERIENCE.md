---
name: E04 Wedding Bundle Experience
status: final
updated: "2026-12-17"
design: "../../../DESIGN.md"
sources:
  - "../../../../epic-wedding-bundle.md"
  - "../../../../initiative-wishwed.md"
---

## Screens and IA

Fifth-wish/premium trigger â†’ Bundle offer â†’ purchase review â†’ provider result â†’ requested premium tool. Premium tools: theme picker, QR/invite assets, branded keepsake and message export, thank-you studio, priority payout tracking. P1 adds wish merge review and confirmation.

## Key flows

### Purchase and use a Bundle feature

Show â‚¹499 one-time price, feature list, and final payable total. Keep the offer dismissible. Lock entitlements until server-confirmed payment success. After success, continue into the feature that opened the offer.

### Merge wishes (P1)

Only Available/In Progress wishes can be selected. Preview combined target and confirmed amount. On confirmation, keep the merged wish visible, close source wishes with links, and preserve contributor records. No Free slot is restored.

## State patterns

| State | Behavior |
|---|---|
| Offer dismissed | Return to the original screen without losing data. |
| Purchase pending/failed | No entitlement; status and retry shown. |
| Duplicate callback | One purchase and one entitlement set. |
| No messages | Export empty-state explanation. |
| Unpublished link | Offer publish action before QR/invite generation. |
| Ineligible merge | Explain allowed states and retain selections. |
| Updated amounts | Refresh before merge confirmation. |
| Merge success | Show merged wish, closed source references, preserved history. |

## Component patterns

Non-blocking Bundle value card; one-time price summary; theme preview tiles; QR/invite preview; export action; merge comparison panel; single confirmation dialog.

## Microcopy and accessibility

Provide keyboard access to theme previews and controls. Announce export completion and purchase status. Bundle benefits remain text, not image-only. Confirmation reads source and resulting wish details.

## Mockups and visual references

Shared prototype: [WishWed UX prototype](../../../mockups/wishwed-ux-prototype.html).

## System impact and deferred

None. No open UX questions.

