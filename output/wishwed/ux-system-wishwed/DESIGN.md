---
name: WishWed
description: Warm, celebratory wedding gifting with precise financial states and clear contribution choices.
status: final
updated: "2026-12-17"
colors:
  canvas: '#FAF8F5'
  surface: '#FFFFFF'
  surface-soft: '#F1EEE8'
  ink: '#1F2421'
  ink-muted: '#58625D'
  border: '#D7D2C8'
  primary: '#1E5948'
  primary-hover: '#164437'
  terracotta: '#984832'
  marigold: '#E6C36A'
  success: '#286243'
  success-surface: '#EEF5EE'
  warning: '#735000'
  warning-surface: '#FFF4D8'
  danger: '#9B3030'
  danger-surface: '#FCEDEC'
  info: '#536172'
typography:
  display:
    fontFamily: "Georgia, 'Times New Roman', serif"
    fontSize: 'clamp(2rem, 5vw, 3.25rem)'
    fontWeight: '500'
    lineHeight: '1.08'
    letterSpacing: '-0.025em'
  heading:
    fontFamily: "Georgia, 'Times New Roman', serif"
    fontSize: '1.625rem'
    fontWeight: '500'
    lineHeight: '1.2'
  body:
    fontFamily: "Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: '1rem'
    fontWeight: '400'
    lineHeight: '1.5'
  label:
    fontFamily: "Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: '0.875rem'
    fontWeight: '600'
    lineHeight: '1.35'
  amount:
    fontFamily: "Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: '1.125rem'
    fontWeight: '650'
    lineHeight: '1.25'
    letterSpacing: '-0.015em'
rounded:
  sm: 8px
  md: 12px
  lg: 18px
  xl: 26px
  full: 9999px
  DEFAULT: 12px
spacing:
  '1': 4px
  '2': 8px
  '3': 12px
  '4': 16px
  '5': 20px
  '6': 24px
  '8': 32px
  '10': 40px
  '12': 48px
  gutter-mobile: 20px
  gutter-wide: 32px
  section-gap: 48px
components:
  button-primary:
    background: '{colors.primary}'
    foreground: '{colors.surface}'
    hover: '{colors.primary-hover}'
    radius: '{rounded.full}'
    min-height: 48px
  button-secondary:
    background: '{colors.surface}'
    foreground: '{colors.primary}'
    border: '{colors.primary}'
    radius: '{rounded.full}'
    min-height: 48px
  button-quiet:
    background: '{colors.surface-soft}'
    foreground: '{colors.ink}'
    radius: '{rounded.full}'
    min-height: 48px
  card:
    background: '{colors.surface}'
    border: '{colors.border}'
    radius: '{rounded.lg}'
    padding: '{spacing.6}'
  wish-progress:
    track: '{colors.surface-soft}'
    fill: '{colors.primary}'
    radius: '{rounded.full}'
    height: 8px
  status-success:
    foreground: '{colors.success}'
    background: '{colors.success-surface}'
  status-pending:
    foreground: '{colors.warning}'
    background: '{colors.warning-surface}'
  status-error:
    foreground: '{colors.danger}'
    background: '{colors.danger-surface}'
  status-neutral:
    foreground: '{colors.info}'
    background: '{colors.surface-soft}'
---

## Brand & Style

WishWed combines the warmth of wedding stationery with the clarity of a finance tool. Ivory surfaces and soft borders create calm; evergreen marks action and progress; terracotta is a restrained celebratory accent. Couple names and keepsake headlines may use a serif face. Instructions, controls, notes, and every rupee amount use a legible sans-serif with tabular numerals.

## Colors

- **Canvas** `{colors.canvas}` is the warm page background; **surface** `{colors.surface}` holds cards and forms.
- **Ink** `{colors.ink}` and **muted ink** `{colors.ink-muted}` carry body copy and secondary labels. Both meet the 4.5:1 contrast target on the light surfaces.
- **Primary** `{colors.primary}` is the main contribution, publish, and withdraw action. **Primary hover** `{colors.primary-hover}` is interactive feedback only.
- **Terracotta** `{colors.terracotta}` is a small celebratory accent for keepsake details and decorative moments. Do not use it as a competing primary action.
- **Marigold** `{colors.marigold}` is decorative or a small icon fill only; never place body text directly on it.
- **Success, warning, danger, and info** use their semantic foreground and soft background pair. Each status includes a word label and optional icon; color alone never carries meaning.
- **Border** `{colors.border}` separates surfaces without heavy boxes. Use `{colors.surface-soft}` for quiet panels, progress tracks, and disabled contexts.

## Typography

Use `{typography.display}` and `{typography.heading}` for couple names and short emotional headings. Use `{typography.body}` for instructions, notes, and descriptions; `{typography.label}` for field and status labels; and `{typography.amount}` for currency. Rupee values use tabular numerals, Indian digit grouping, and a visible “₹” prefix. Do not use all-caps for long labels or small helper text.

## Layout & Spacing

Use the four-pixel rhythm in `{spacing.1}` through `{spacing.12}`. Mobile pages use `{spacing.gutter-mobile}` gutters and a single content column. Wide layouts use `{spacing.gutter-wide}` gutters, a readable content width up to 1200px, and two columns only when the information benefits from comparison. Keep public wish cards in one column on phones. Use `{spacing.section-gap}` between major sections. Breakpoints: 640px for compact-to-tablet behavior and 960px for full desktop navigation.

## Elevation & Depth

Prefer surface contrast and a thin `{colors.border}` line over shadows. Use a soft shadow only for a raised bottom sheet, modal, or sticky mobile action bar. Never add depth to progress bars or status badges.

## Shapes

Use `{rounded.lg}` for wish cards and panels, `{rounded.md}` for fields and compact surfaces, and `{rounded.full}` for buttons, amount chips, and status pills. Keep corners consistent across each surface; do not mix sharp and pill-shaped controls in one action group.

## Components

- **Primary button:** `{components.button-primary}`. One dominant action per view; pair icon and text when the icon is not universally clear.
- **Secondary and quiet buttons:** `{components.button-secondary}` and `{components.button-quiet}`. Use for “Copy link,” “Choose another wish,” and “View details.”
- **Wish card:** `{components.card}` with title, short description, target and collected amounts, textual status, progress, and one clear contribution action. A closed or fully funded card has no active contribution button.
- **Progress:** `{components.wish-progress}` with a nearby text value such as “₹84,000 of ₹1,20,000” and “₹36,000 left.”
- **Amount input:** rupee prefix, numeric keypad on mobile, suggested amount chips, clear validation, and enough width for common Indian amount lengths.
- **Status badges:** use `{components.status-success}`, `{components.status-pending}`, `{components.status-error}`, or `{components.status-neutral}` with a readable label.
- **Money summary:** group Total gifted, Pending settlement, Ready to withdraw, and WishWed Wallet as separately labeled values. Do not combine them into one balance.
- **Overflow choice:** use two radio-card options, “Choose a wish” and “Let WishWed route it,” followed by a visible allocation breakdown and wallet remainder before payment.
- **Dialogs and sheets:** mobile uses a bottom sheet with a visible title and close control; desktop uses a centered dialog. Keep one modal layer at a time and preserve the underlying context.

## Do's and Don'ts

- Do show payment amount, fee, allocation, and wallet treatment before provider handoff.
- Do use `Pending`, `Confirmed`, `Ready to withdraw`, and `Wallet` consistently.
- Do show the ₹499 one-time Bundle price and entitlements before purchase.
- Do keep important actions at least 48×48 CSS pixels on touch screens.
- Don’t use a confetti or success screen before the provider confirms payment.
- Don’t imply a WishWed Wallet is a separately issued or stored-value instrument.
- Don’t use a countdown, limited-time offer, or guilt copy to pressure an upgrade.
- Don’t hide status text in color, icon, hover-only information, or animation.
