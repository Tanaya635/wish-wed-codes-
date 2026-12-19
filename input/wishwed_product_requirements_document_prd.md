# Product Requirements Document (PRD): WishWed

| Document Metadata | Details |
| :--- | :--- |
| **Product Name** | WishWed (Working Name) |
| **Document Version** | v1.0 (MVP Release) |
| **Target Market** | India-first |
| **Document Status** | Draft for Engineering, Design & Pilot Validation |
| **Core Positioning** | *"Give them what they wish for, not what you think they need."* |

---

## 1. Executive Summary & Product Vision

### 1.1 Vision
Help engaged and newlywed couples in India receive gifts they genuinely value by providing a shared digital wishlist where guests can pool money toward specific items, experiences, or life goals, while couples withdraw settled funds directly to their verified bank accounts.

### 1.2 Problem Statement
* **Couples (Ages ~24–35):** Often receive duplicate, impractical, or bulky physical gifts that create storage and transport headaches, while struggling to coordinate contributions toward high-value goals like honeymoons or home setup.
* **Wedding Guests:** Frequently default to generic cash envelopes (*shagun*) or guess at physical items because they lack visibility into what the couple actually needs—especially long-distance guests who face shipping friction.
* **Families & Organizers:** Spend significant effort tracking, packing, and transporting physical gifts during hectic wedding events.

### 1.3 MVP Strategy & Scope Guardrails
* **Lean v1 Validation:** Validate core demand—whether couples publish wishlists, whether guests contribute digitally, and whether couples convert on paid bundles—before building a full e-commerce marketplace or inventory management.
* **Zero Physical Reward Logistics:** Replace single-winner physical return gifts with lightweight, zero-fulfillment digital milestone recognition and keepsakes.
* **No Brand Collaborations in v1:** Monetization relies strictly on direct couple bundles, optional transparent service fees, and passive affiliate links pasted by couples.

---

## 2. Target Personas

| Persona | Profile & Context | Primary Needs & Jobs-to-be-Done |
| :--- | :--- | :--- |
| **Couple (Primary Customer)** | Engaged couples (typically 24–35) planning a wedding in India, setting up a home, or funding a honeymoon. | Build a personalized wishlist quickly; share a single link on WhatsApp/social; track contributions transparently; thank guests easily; withdraw settled funds safely. |
| **Wedding Guest (Contributor)** | Friends, colleagues, and multi-generational relatives with varying budgets and digital comfort levels. | Open the link without creating an account; understand wish progress immediately; contribute effortlessly via UPI/cards; leave a meaningful note/keepsake; feel part of shared milestones. |
| **Platform Admin (Internal)** | Operations, compliance, and support team. | Verify couple KYC/bank details; monitor payment settlements; resolve refunds/disputes; moderate reported pages; track platform health. |

---

## 3. User Journeys

### 3.1 Couple Journey
1. **Onboarding:** Couple registers/signs in and sets up their wedding profile (names, cover photo, wedding date, short welcome note).
2. **Wishlist Creation:** Couple creates wishes (title, description, target amount, optional external product/experience link) up to the Free tier creation cap (4 total wishes created).
3. **Publishing & Sharing:** Couple publishes the page and distributes the public link (or QR/invite asset) across WhatsApp, email, and social channels.
4. **Optional Upgrade (Wedding Bundle):** When attempting to create a 5th wish or unlocking custom themes, invite cards, or thank-you/keepsake tools, the couple purchases a one-time flat-fee **Wedding Bundle**.
5. **Monitoring & Engagement:** Couple monitors real-time progress bars, contributor notes, and milestone unlocks on their dashboard.
6. **Verification & Payout:** Couple completes KYC and bank account verification and initiates withdrawals for settled funds.

### 3.2 Guest Journey
1. **Discovery:** Guest opens the couple's public URL on mobile or desktop (no mandatory login/signup).
2. **Browsing:** Guest views all wishes with live target, collected, and remaining amounts, plus status badges (*Available*, *In Progress*, *Fully Funded*).
3. **Selection & Contribution:** Guest selects an active wish, enters a contribution amount, reviews any pre-payment fee or excess-fund disclosure, and proceeds to checkout.
4. **Payment:** Guest completes payment via supported Indian payment rails (UPI, debit/credit cards, net banking).
5. **Post-Payment Keepsake & Note:** Upon payment confirmation, the guest receives a **shareable digital keepsake card** and can submit an optional **prompted memory/toast note** (with an anonymous display option).
6. **Milestone Celebration:** If the contribution falls in the final stretch or completes the target, the guest receives digital recognition (e.g., *Final Stretch Crew* tag) and unlocks any couple-authored milestone update.

---

## 4. Functional Requirements

### 4.1 Couple Module

| ID | Requirement | Description & Rules | Priority |
| :--- | :--- | :--- | :--- |
| **FR-C01** | **Account & Wedding Profile** | Sign up/login via email/phone OTP; configure couple names, wedding date, cover image, and welcome message. | P0 (MVP) |
| **FR-C02** | **Wishlist Item CRUD** | Add, edit, publish, and manually close wishes. Each wish includes title, description, target amount (₹), optional image, and optional external link. No hard cap on total wishlist ₹ value on Free tier. | P0 (MVP) |
| **FR-C03** | **Creation Slot Accounting** | Free tier allows up to **4 total wishes created**. Deleting or merging wishes does **not** refund creation slots. Creating a 5th wish triggers the Wedding Bundle upgrade prompt. | P0 (MVP) |
| **FR-C04** | **Public Shareable Page** | Generate a clean, mobile-first public link accessible to guests without login. | P0 (MVP) |
| **FR-C05** | **Contribution & Payout Dashboard** | Display total collected, pending settlement, available-to-withdraw balance, item-level progress, contributor list, and prompted notes. | P0 (MVP) |
| **FR-C06** | **KYC & Bank Withdrawal** | Capture and verify couple bank details/KYC per payment gateway rules; allow withdrawal requests for settled funds with clear payout status tracking. | P0 (MVP) |
| **FR-C07** | **Wedding Bundle Upgrade Flow** | One-time flat-fee checkout unlocking extra wish creation slots, custom page themes, shareable QR/invite graphics, and thank-you/keepsake export tools. | P0 (MVP) |
| **FR-C08** | **Wish Merging (Bundle Feature)** | Allow Bundle users to merge two *Available* or *In Progress* wishes into a single combined wish, summing confirmed contributions against a new combined target while preserving contributor records. | P1 |

### 4.2 Guest Experience & Milestone Module

| ID | Requirement | Description & Rules | Priority |
| :--- | :--- | :--- | :--- |
| **FR-G01** | **Wishlist Browsing & Live Progress** | Show all wishes with target amount, confirmed amount collected, remaining balance, and clear status indicators. | P0 (MVP) |
| **FR-G02** | **Flexible Contribution Checkout** | Allow guests to select suggested amounts or enter a custom amount. Display exact fee breakdown (if applicable) before payment initiation. | P0 (MVP) |
| **FR-G03** | **Payment Gateway Integration** | Support UPI, cards, and net banking via a regulated Indian payment aggregator; update wish totals **only** upon server-verified payment success. | P0 (MVP) |
| **FR-G04** | **Automatic Item Locking** | Immediately transition a wish to *Fully Funded* and disable further contributions once confirmed contributions equal the target amount. | P0 (MVP) |
| **FR-G05** | **Prompted Memory / Toast Notes** | Provide optional, engaging prompts (e.g., *"Best marriage advice"*, *"Favorite memory with the couple"*, *"Must-play dance song"*) plus an *"Display as Anonymous"* toggle. | P0 (MVP) |
| **FR-G06** | **Shareable Digital Keepsake Card** | Generate a clean post-payment confirmation graphic displaying the wish supported and guest note, ready to download or share on WhatsApp/Instagram. | P0 (MVP) |
| **FR-G07** | **Shared Milestone Recognition** | Replace physical return gifts with digital milestone moments: award a *Final Stretch Crew* badge to contributors in the final funding threshold (e.g., last 15–20%) and unlock a couple-written note/photo at 50% or 100% completion. | P0 (MVP) |
| **FR-G08** | **Squad / Side Tallies & Group Chip-In** | Allow guests to tag contributions by group (*Bride's Squad*, *Groom's Side*, *Friends*) and coordinate split-gift links among friends. | P1 |

### 4.3 Admin & Operations Module

| ID | Requirement | Description & Rules | Priority |
| :--- | :--- | :--- | :--- |
| **FR-A01** | **User & Page Moderation** | View couple profiles, review reported content, and suspend fraudulent or policy-violating wishlists. | P0 (MVP) |
| **FR-A02** | **Payment & Settlement Ledger** | Track all payment intents, gateway webhooks, fee deductions, settlements, and couple payouts. | P0 (MVP) |
| **FR-A03** | **Refunds, Disputes & Reversals** | Admin workflow to process refunds/chargebacks, adjust wish balances, and log audit trails. | P0 (MVP) |

---

## 5. Wishlist State Model & Business Logic

### 5.1 Wishlist Item Lifecycle

| State | Trigger / Condition | Guest Visibility & Action |
| :--- | :--- | :--- |
| **Available** | Item published; confirmed contributions = ₹0. | Visible; open for contributions. |
| **In Progress** | Confirmed contributions > ₹0 and < Target Amount. | Visible with live progress bar; open for remaining amount. |
| **Fully Funded** | Confirmed contributions == Target Amount. | Visible with *Fully Funded* badge; contribution button disabled automatically. |
| **Manually Closed** | Couple manually closes item before reaching target. | Visible as closed (or archived per couple setting); contribution button disabled. |

### 5.2 Critical Edge Cases & Transaction Rules
1. **Concurrency & Atomic Locking:**
   * All balance updates must execute inside atomic, transaction-safe database operations using server-verified webhook events.
   * If two guests initiate payments simultaneously that would push an item over 100%, the first confirmed payment completes and locks the item; the second payment triggers the **Excess Contribution Rule**.
2. **Pending & Failed Payments:**
   * Payments in `PENDING` or `FAILED` states do **not** increment the collected balance, do **not** lock items, and do **not** issue keepsake cards or milestone badges.
3. **Excess Contribution Handling:**
   * **Option A (Strict Cap - Recommended for MVP Simplicity):** Restrict guest input to `<= Remaining Amount` for that wish.
   * **Option B (Overflow Routing):** If a guest enters more than the remaining balance (or a concurrent payment locks the item mid-checkout), require explicit pre-payment consent to route the excess to another active wish or a general couple fund—or auto-refund the excess per gateway capabilities.
4. **Refunds & Chargebacks After Completion:**
   * If a confirmed contribution is refunded after an item hits *Fully Funded*, deduct the refunded amount from the item's collected balance, reopen the item to *In Progress* (unless the couple has already withdrawn the funds or manually closed it), and revoke milestone completion tags associated with the reversed transaction.
   * Fee refundability (whether service/gateway fees are retained or returned) must be disclosed clearly prior to payment.

---

## 6. Monetization & Tier Architecture

*Note: Brand collaborations and merchant inventory are excluded from v1.*

| Feature / Dimension | Free Starter Tier | Paid Wedding Bundle (One-Time Flat Fee) |
| :--- | :--- | :--- |
| **Wishlist Creation Allowance** | Up to **4 total wishes created** (no slot refund on delete/merge) | **Expanded / Unlimited wish slots** + wish merging |
| **Total Wishlist ₹ Cap** | **No hard cap** on total gift amount collected | **No hard cap** on total gift amount collected |
| **Public Page & Live Progress** | Standard clean theme + shareable URL | **Custom wedding themes**, couple styling & countdowns |
| **Invite & Sharing Assets** | Standard text link sharing | **Custom QR codes & shareable invite cards** |
| **Guest Keepsakes & Notes** | Standard prompted notes & basic confirmation card | **Branded digital keepsake cards** + full message/CSV export & thank-you studio |
| **Bank Withdrawals** | Standard KYC verification & payout schedule | Standard KYC verification + priority payout tracking |
| **Platform Revenue Mechanism** | Optional **small, transparent service fee** on contributions (validated in pilot) + **affiliate commissions** on optional couple-pasted links | **Direct one-time flat fee** paid by couple at upgrade trigger + affiliate commissions |

---

## 7. Non-Functional, Compliance & Security Requirements

* **Payment & Regulatory Compliance (India):**
  * Integrate a regulated Indian payment aggregator supporting KYC, compliant settlement flows, automated webhooks, and refund APIs.
  * Never hold or route funds outside the payment provider's approved compliance model.
  * Display clear disclosures on service fees, payout timelines, excess-fund rules, and refund policies before payment confirmation.
* **Data Security & Privacy:**
  * Encrypt bank account numbers, KYC documents, and PII at rest and in transit (TLS 1.2+).
  * Enforce strict role-based access control (RBAC) so guests cannot view private financial details or contributor email/phone numbers, and anonymous contributors remain hidden on public pages.
* **Reliability & Performance:**
  * Public wishlist pages must load in `< 2.5 seconds` on 4G mobile networks.
  * Webhook processing must be idempotent so duplicate gateway callbacks never double-count contributions.

---

## 8. Success Metrics (Pilot & Launch KPIs)

| Metric | Definition | Target / Validation Goal |
| :--- | :--- | :--- |
| **Couple Activation Rate** | `%` of registered couples who publish a wishlist with at least 1 wish | Validate smooth onboarding & setup |
| **Guest Contribution Conversion** | `%` of unique wishlist visitors who complete a successful payment | Validate checkout trust & low friction |
| **Average Contribution Value (ACV)** | Mean confirmed contribution amount (₹) per transaction | Benchmark gifting size & unit economics |
| **Free-to-Bundle Upgrade Rate** | `%` of active couples purchasing the one-time Wedding Bundle | Validate willingness-to-pay for bundle perks |
| **Net Take Rate** | `(Gross Bundle + Service + Affiliate Revenue - Gateway Fees - Refunds) / Gross Volume` | Ensure positive contribution margin per wedding |
| **Payment & Payout Reliability** | `%` of initiated payments succeeding; `%` of eligible withdrawals settled on time | Zero unresolved settlement discrepancies |

---

## 9. Open Decisions & Pilot Rollout Plan

### 9.1 Pre-Build Decisions to Lock
1. **Service Fee Framing:** Decide whether the Free tier includes a small disclosed service fee (e.g., 1.5%–2% guest-paid vs. couple-deducted) or launches at 0% fee during the initial pilot to maximize conversion.
2. **Bundle Price Point:** Select initial pilot pricing (e.g., ₹499 or ₹799 one-time) to test conversion.
3. **Excess-Fund Default:** Confirm whether v1 caps contribution input strictly at the remaining wish balance (`Option A`) to keep MVP checkout and refunds simple.

### 9.2 Rollout Milestones
* **Phase 1 — Compliance & Wireframes:** Finalize payment aggregator KYC/settlement flow and complete mobile-first UX wireframes for Couple Dashboard, Public Wishlist, Checkout, and Keepsake Card.
* **Phase 2 — MVP Engineering & QA:** Build P0 features, atomic locking, idempotent payment webhooks, and admin ledger tools.
* **Phase 3 — Closed Pilot (5–10 Real Weddings):** Onboard 5–10 engaged couples, monitor live guest conversion, gather feedback on prompted notes/keepsakes and bundle pricing, and refine before open launch.