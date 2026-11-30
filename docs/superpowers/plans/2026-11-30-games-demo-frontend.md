# Games Demo Frontend — Implementation Plan

> **For the implementation agent:** REQUIRED SUB-SKILL: use the approved plan-review workflow before coding. Execute tasks in order, keep changes minimal, and report actual test results only.

**Goal:** Build the approved local-only Games storefront demo with buyer, admin, and seller journeys.

**Architecture:** Empty repository; initialize a minimal Next.js App Router + TypeScript application. Use local typed sample data and a small localStorage-backed demo store. Keep route components focused and extract shared UI only when repetition warrants it. No external services or production backend.

**Design reference:** `docs/superpowers/specs/2026-11-30-games-demo-frontend-design.md`, plus the root project documents `PRD.md`, `prompt.md`, `skill.md`, and `structure.md`.

---

## Task 1: Establish the app foundation

**Files:** `package.json`, lockfile, `app/layout.tsx`, `app/globals.css`, `tsconfig.json`, `next.config.ts`, `.gitignore`

1. Initialize the smallest suitable Next.js App Router + TypeScript project.
2. Add only dependencies needed for the approved UI and icons.
3. Define the fixed Games palette, typography, spacing, focus styles, and responsive base layout.
4. Ensure all environment files are ignored; do not create real environment values.
5. Add a concise README describing local setup and the demo-only boundary.

**Verification:** install from lockfile; run lint/typecheck/build scripts once available. Inspect `.gitignore` and repository file list for environment files before any commit.

## Task 2: Add typed sample data and demo state

**Files:** `lib/demo/types.ts`, `lib/demo/seed.ts`, `lib/demo/storage.ts`, `lib/demo/transitions.ts`, tests for transitions/storage

1. Define Product, DemoOrder, DemoSeller, WalletLedgerEntry, payment-state, and order-status types.
2. Add a small clearly fictional seed catalogue, seller list, and sample buyer wallet state. Do not invent claims, reviews, ratings, or delivery promises.
3. Implement versioned localStorage read/write with safe parsing and seed fallback.
4. Implement reset-to-seed.
5. Implement validated order transitions and timeline events; prohibit arbitrary jumps and prevent unpaid/cancelled/expired orders from seller fulfilment.
6. Keep payment state distinct from order status.

**Verification:** unit tests for allowed/denied transitions, timeline creation, malformed storage fallback, persistence serialization, and reset.

## Task 3: Build shared storefront shell and home page

**Files:** `app/(store)/layout.tsx`, `app/(store)/page.tsx`, `components/layout/*`, `components/catalogue/*`

1. Create responsive header, navigation, footer, and visible demo-mode notice.
2. Build the homepage with purposeful category entry points and selected sample products.
3. Use solid palette surfaces, accurate Lucide icons, clear typography, and product-led hierarchy.
4. Avoid dead links and generic repeated card sections.

**Verification:** route renders; links navigate; keyboard focus is visible; inspect 360px, 390px, 768px, 1024px, and 1440px.

## Task 4: Build catalogue and product details

**Files:** `app/(store)/katalog/page.tsx`, `app/(store)/produk/[slug]/page.tsx`, catalogue components

1. Implement catalogue search, category filtering, sorting, and empty results.
2. Build product cards with sample image/placeholder, title, price, and availability.
3. Build product details with description, included items, terms, availability, variant selection if applicable, and purchase action.
4. Handle unknown slugs and unavailable products.

**Verification:** tests for filtering/search helpers where extracted; manual checks for empty, unavailable, and valid product states.

## Task 5: Build buyer checkout and order tracking

**Files:** `app/(store)/checkout/page.tsx`, `app/(store)/checkout/[orderNumber]/page.tsx`, `app/(store)/cek-pesanan/page.tsx`, `app/akun/pesanan/page.tsx`, `app/akun/saldo/page.tsx`, checkout/order components

1. Implement selected product/variant/quantity handoff to checkout.
2. Validate Indonesian-format demo WhatsApp contact and show a clear order summary.
3. Offer QRIS demo and wallet demo only; wallet appears only in the demo signed-in buyer state with sufficient sample balance.
4. Create local orders with unique non-sequential-looking demo references and duplicate-submit protection.
5. Show simulated QRIS state with explicit no-payment-collected wording and no scannable QR.
6. Show fictional wallet debit/ledger behavior only within demo state.
7. Build order lookup/history and readable status timeline. Show fictional delivery notes only after demo completion.
8. Add invalid contact, insufficient balance, missing order, pending, success, and error states.

**Verification:** tests for checkout validation and duplicate-submit/state helpers; manual end-to-end buyer flow for each payment simulation; confirm no real payment action exists.

## Task 6: Build admin and seller workspaces

**Files:** `app/admin/layout.tsx`, `app/admin/page.tsx`, `app/admin/pesanan/page.tsx`, `app/admin/katalog/page.tsx`, `app/admin/pengaturan/page.tsx`, `app/seller/layout.tsx`, `app/seller/page.tsx`, `app/seller/pesanan/page.tsx`, operational components

1. Add a demo role switcher clearly marked as navigation simulation, not access control.
2. Build admin overview and order queue with search/status filters and order details.
3. Allow admin to assign only eligible paid orders to a sample seller.
4. Add a minimal sample catalogue editor if it can be completed without introducing unnecessary complexity.
5. Build seller assigned queue and processing/completion actions.
6. Keep timeline and order status consistent across buyer, admin, and seller views.
7. Add demo reset with a confirmation step.

**Verification:** tests for assignment eligibility and seller transition rules; manual admin-to-seller-to-buyer lifecycle; verify role switcher does not claim real security.

## Task 7: Quality and final review

**Files:** affected app/components/tests/docs

1. Run formatter/linter, TypeScript check, unit tests, and production build.
2. Fix all material errors.
3. Inspect all key journeys and responsive layouts at 360px, 390px, 768px, 1024px, and 1440px.
4. Check keyboard operation, focus, contrast, touch targets, reduced motion, and loading/empty/error/disabled states.
5. Search the repository for emoji in UI copy, explanatory parentheticals in UI copy, fake ratings/claims, payment/provider credentials, and environment files.
6. Inspect staged file paths before any commit; never stage `.env`, `.env.*`, or secrets.
7. Update README with actual commands and limitations.

**Verification:** report exact command outcomes and any checks that could not be run. Do not claim production readiness.

---

## Final handoff

Report:
- Buyer, admin, and seller demo journeys implemented.
- Demo-only limitations and production items intentionally omitted.
- Commands run and their actual results.
- Responsive viewports inspected.
- Any known defects or unfinished work.
- Confirm that no `.env` file or secret was committed.
