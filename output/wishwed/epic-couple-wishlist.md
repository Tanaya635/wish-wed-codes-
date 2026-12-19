---
title: "E01 — Couple Setup and Wishlist Publishing"
status: draft
parent: "initiative-wishwed.md"
source: "../../input/wishwed_product_requirements_document_prd.md"
---

# E01 — Couple Setup and Wishlist Publishing

## Outcome and boundary

Couples can create an account and wedding profile, create wishes within the Free tier allowance, and publish a mobile-first page with a shareable link. Bundle purchase and premium styling are in [E04](epic-wedding-bundle.md); balance accounting, KYC, and withdrawals are in [E03](epic-funds-operations.md).

## Stories and acceptance criteria

### E01-S01 — Create an account and wedding profile

As a couple, I want to sign in and set up our wedding profile so guests know whose wishlist they are viewing.

- **AC1:** Given a visitor without an account, when they complete the supported email or phone OTP flow, then the system creates or authenticates the account only after OTP verification.
- **AC2:** Given an authenticated couple, when they save names, wedding date, cover image, and welcome message, then the profile displays the saved values on the couple dashboard.
- **AC3:** Given an invalid or expired OTP, when the couple submits it, then the system does not authenticate the account and explains that verification failed.

Source: FR-C01.

### E01-S02 — Create and manage wishes

As a couple, I want to add, edit, publish, and close wishes so guests can contribute toward things we value.

- **AC1:** Given a couple creating a wish, when they provide a title and target amount, then the system saves the wish; description, image, and external link are optional.
- **AC2:** Given a saved wish, when the couple edits its details or publishes it, then the public page uses the saved details and the wish’s published state.
- **AC3:** Given an open wish, when the couple manually closes it, then guests can no longer start contributions to it.
- **AC4:** Given a Free tier account that has created four wishes, when the couple attempts to create another, then the system preserves the four existing creation slots and presents the bundle upgrade path.
- **AC5:** Given a wish is deleted or merged, when the couple later creates another wish, then the consumed Free tier creation slot is not restored.

Source: FR-C02, FR-C03. Manually closed wishes remain visible with a closed badge and no contribution action (D-07).

### E01-S03 — Publish and share the wishlist

As a couple, I want a public link for our wishlist so guests can open it from messages without signing in.

- **AC1:** Given a couple has a profile and at least one published wish, when they publish the page, then the system provides a public URL that guests can open without an account.
- **AC2:** Given a guest opens the URL on a mobile device, when the page loads, then the profile and published wishes are readable and the page meets the under-2.5-second 4G load target.
- **AC3:** Given a wish is unpublished or manually closed, when a guest views the page, then the system does not offer a contribution action for that wish.

Source: FR-C04, FR-G01; performance target from §7.

