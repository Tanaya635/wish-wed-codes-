---
title: "E01 UX â€” Couple Setup and Wishlist Publishing"
status: final
updated: "2026-12-17"
sources:
  - "../../../../epic-couple-wishlist.md"
  - "../../../../initiative-wishwed.md"
  - "../../../DESIGN.md"
  - "../../../EXPERIENCE.md"
companions:
  - EXPERIENCE.md
---

# E01 UX â€” Couple Setup and Wishlist Publishing

## Context and inherited system

This epic designs account/profile setup, wish management, and publishing for E01. It inherits the shared tokens and interaction rules in [DESIGN.md](../../../DESIGN.md) and [EXPERIENCE.md](../../../EXPERIENCE.md). Product scope comes from [E01](../../../../epic-couple-wishlist.md), the WishWed PRD, and decision D-07 for manually closed wishes.

## Screens and IA

| Surface | Reached from | Purpose | Story / requirement |
|---|---|---|---|
| Sign-in | Entry / shared linkâ€™s couple action | Verify email or phone with OTP | E01-S01 / FR-C01 |
| Profile setup | First verified session | Collect names, wedding date, cover image, and welcome note | E01-S01 / FR-C01 |
| Wishes overview | Couple home | Create, edit, reorder, publish, and close wishes; show Free slots | E01-S02 / FR-C02, C03 |
| Wish editor | Add or edit action | Capture title and target; optional description, image, and external link | E01-S02 / FR-C02 |
| Publish preview | Publish action | Preview the public page at mobile and desktop widths; confirm the public link | E01-S03 / FR-C04 |
| Bundle offer | Fifth wish or Bundle-only feature | Explain the â‚¹499 one-time Bundle without disrupting existing pages | E04-S01 / FR-C03, C07 |

## Flows and journeys

### Create and publish the first wish

1. The couple signs in with email or phone and enters the one-time code.
2. The profile form collects names and wedding date. Cover image and welcome note are optional. Each field keeps its value after an upload or network error.
3. The wishes overview starts with an empty state and one primary action: **Add your first wish**.
4. The editor requires a title and positive target amount. Description, image, and external link are optional. Save returns to the wishes overview with the new card in the coupleâ€™s chosen order.
5. The preview shows the public page, statuses, and exact remaining amount. Publish returns a public link with **Copy link** and **Share** actions.

### Manage the Free allowance

The wishes overview shows â€œ{N} of 4 wishes created.â€ The count includes deleted and merged wishes and never decreases. At four created wishes, the fifth-wish action opens the Bundle offer; it does not prevent edits, guest contributions, or withdrawals. After verified Bundle purchase, the creation limit no longer blocks new wishes.

### Close a wish

The couple confirms **Close wish** with a short explanation that guests cannot contribute afterward. The wish stays on the public page with **Manually Closed** and its existing collected amount. It remains in the coupleâ€™s history; the contribution action is disabled.

## States and edge cases

| Surface | State | Treatment |
|---|---|---|
| Sign-in | Invalid/expired OTP | Keep phone/email; say â€œThat code expired. Request a new one.â€ Do not authenticate. |
| Sign-in | Retry limit or provider outage | Explain the temporary issue; keep the form and offer a later retry. |
| Profile | Required field missing | Show message under the field and focus the first error. Do not clear valid fields. |
| Image upload | Uploading / failed / unsupported | Show upload progress and file guidance; retain other profile values and offer retry/remove. |
| Wishes overview | No wishes | â€œStart with one thing youâ€™d love.â€ Offer Add wish. |
| Wish editor | Invalid amount | Require a positive rupee amount and show the exact field error. |
| Free cap | Fifth wish attempted | Show â‚¹499 one-time price and feature list. Dismiss returns to the existing wish list. |
| Publish | Save fails / link unavailable | Keep draft data, show retry, and never label an unpublished page as live. |
| Wish closed | Public page loads | Show Manually Closed badge and no contribution action. |
| Stale progress | Guest payment arrives during edit | Do not overwrite the server total with the edit form; refresh progress separately. |

## Component and visual deltas

No new global tokens. Use a compact slot counter, wish editor, mobile preview frame, and reusable confirmation dialog. The slot counter is informative and neutral, not a warning color. Use the primary action only for the next task in the setup flow. Editing and closing use secondary or quiet actions.

## Microcopy and accessibility

- Use â€œCreate account,â€ â€œVerify code,â€ â€œAdd a wish,â€ â€œPublish wishlist,â€ and â€œClose wish.â€
- Say â€œ4 of 4 wishes createdâ€ rather than â€œlimit reached.â€
- State optional fields directly; do not mark every required label with an unexplained symbol.
- OTP fields support paste, keyboard navigation, and accessible labels. Provide a single logical code entry for assistive technology.
- Keep image crop controls keyboard accessible. Announce upload completion or failure without moving focus unexpectedly.
- Amount input has a visible â‚¹ label, Indian number grouping in the preview, and numeric keypad on mobile.

## Mockups and visual references

The shared [interactive prototype](../../../mockups/wishwed-ux-prototype.html) includes the couple dashboard and public wishlist. It is a concept, not production code.

## System impact and deferred

None. This epic uses shared wish cards, progress, status, form, and navigation patterns.

## Open questions

None.

