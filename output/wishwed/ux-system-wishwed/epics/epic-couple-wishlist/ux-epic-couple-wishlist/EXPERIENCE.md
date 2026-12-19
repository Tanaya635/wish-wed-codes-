---
name: E01 Couple Setup Experience
status: final
updated: "2026-12-17"
design: "../../../DESIGN.md"
sources:
  - "../../../../epic-couple-wishlist.md"
  - "../../../../initiative-wishwed.md"
---

## Screens and IA

Sign-in and OTP â†’ profile setup â†’ wishes overview â†’ wish editor â†’ public preview â†’ publish and share. Fifth-wish and premium actions hand off to the Bundle offer in E04. The layout uses the shared mobile top bar and wide-screen left navigation.

## Key flows

### First publish

1. Verify email or phone by OTP (E01-S01).
2. Set couple names, date, optional cover, and welcome note.
3. Add a wish with a required title and rupee target; optional description, image, and link (E01-S02).
4. Preview statuses and exact progress at mobile width.
5. Publish and copy/share the public link (E01-S03).

### Free-tier wish creation

Show the created-slot count beside **Add wish**. At four created wishes, show the â‚¹499 Bundle offer. Keep existing wishes and guest payment actions available if the offer is dismissed (E01-S02, E04-S01).

## State patterns

| State | Behavior |
|---|---|
| Empty profile | One action: complete the couple profile. |
| Empty wishes | One action: add the first wish. |
| Invalid OTP | Preserve account identifier; explain expiry and offer a fresh code. |
| Invalid wish | Keep all valid values and show field-level error. |
| Upload failure | Keep profile and wish text; allow image retry or removal. |
| Publish failure | Keep draft; show retry; no public success state. |
| Manually closed | Keep visible with status and no contribution CTA. |
| Free cap | Preserve existing page; show a non-blocking Bundle offer. |

## Component patterns

Use shared form fields, wish cards, status badges, progress bar, primary/secondary buttons, and single-layer confirmation dialog. Slot count is always shown as text. Public preview fits at 360px before desktop expansion.

## Microcopy and accessibility

Visible field labels; inline errors; 48Ã—48px mobile targets; OTP paste; keyboard-operable image controls; focus the first form error; announce upload and publish status. Copy: â€œ4 of 4 wishes created,â€ â€œThis wish is closed to new gifts,â€ and â€œYour wishlist is live.â€

## Mockups and visual references

Shared clickable screens: [WishWed UX prototype](../../../mockups/wishwed-ux-prototype.html).

## System impact and deferred

None. Uses parent `DESIGN.md` and shared experience patterns.

