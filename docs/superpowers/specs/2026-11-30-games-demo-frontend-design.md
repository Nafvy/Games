# Games Demo Frontend — Design Specification

- Date: 2026-11-30
- Status: Approved direction; implementation scope is demo-only
- Repository: `Nafvy/Games`
- Production target domain: `games.nafvystore.my.id`

## 1. Context and source of truth

The project documents `PRD.md`, `prompt.md`, `skill.md`, and `structure.md` define the intended production storefront. They remain the product source of truth. The owner explicitly approved a Demo Frontend first, using temporary sample products. This specification records the narrower first milestone; it does not replace or silently rewrite the production requirements.

The demo must communicate the intended buyer, admin, and seller journeys without pretending that external services or production security already exist.

## 2. Goals

- Build a coherent, responsive storefront for digital game-related goods the store is authorized to distribute.
- Demonstrate catalogue discovery, product detail, checkout, simulated payment, order tracking, and operational dashboards.
- Let a reviewer exercise the order lifecycle locally with sample data.
- Preserve the Games visual identity and hard UI constraints from `skill.md`.
- Keep the codebase small and easy to replace with production services later.

## 3. Explicit demo boundary

Included:
- Next.js App Router and TypeScript, because the repository is empty.
- Local sample catalogue and seeded fictional orders.
- Browser localStorage persistence for non-sensitive demo state.
- Demo role switcher for Buyer, Admin, and Seller navigation.
- Simulated QRIS and simulated wallet payment states.
- Local order lifecycle and seller assignment.
- Admin and seller operational screens.
- A visible demo-mode notice wherever payment or role simulation could be mistaken for a real operation.

Not included:
- Supabase, database, production authentication, authorization, or RLS.
- HypeTopup requests, real QRIS payloads, payment verification, or payment collection.
- Real wallet funding, accounting, or money movement.
- WhatsApp API, OTP, or notifications.
- Real customer data, credentials, redeem codes, or delivery secrets.
- Production deployment configuration or claims of production readiness.

The simulated QRIS screen must not display a scannable or purportedly real payment code. It must clearly state that no payment is collected. The wallet is fictional demo balance only. The role switcher is navigation simulation, not access control.

## 4. User journeys

### Buyer
1. Open the home page and browse featured categories/products.
2. Search or filter the catalogue.
3. Open a product and review its description, included items, availability, and terms.
4. Select an available variant or quantity.
5. Enter a demo WhatsApp contact value.
6. Choose QRIS demo or wallet demo. Wallet is shown only in the demo signed-in buyer state and when the demo balance is sufficient.
7. Review the order summary and create a local demo order.
8. See the simulated payment state and order reference.
9. Track the order and inspect its status timeline.
10. View completed demo delivery instructions, clearly fictional and non-sensitive.

### Admin
1. Open the admin overview.
2. Review demo order counts and status distribution.
3. Search and filter orders.
4. Inspect order details and payment simulation state.
5. Assign an eligible paid order to a sample seller.
6. Review and edit sample catalogue data where implemented.
7. Reset all demo data to the seeded state.

### Seller
1. Open the seller workspace.
2. View only orders assigned to the currently selected demo seller.
3. Open an eligible paid order.
4. Move it to processing.
5. Add a fictional fulfilment note and complete the demo order.
6. The order timeline reflects each permitted transition.

## 5. Routes

Public/store:
- `/` — home
- `/katalog` — catalogue, search, category filters
- `/produk/[slug]` — product detail
- `/checkout` — checkout form and payment selection
- `/checkout/[orderNumber]` — demo payment state and order summary
- `/cek-pesanan` — local demo order lookup
- `/akun/pesanan` — demo buyer order history
- `/akun/saldo` — fictional demo balance and ledger

Admin:
- `/admin` — overview
- `/admin/pesanan` — order queue
- `/admin/katalog` — sample catalogue management
- `/admin/pengaturan` — demo settings and reset

Seller:
- `/seller` — assigned order overview
- `/seller/pesanan` — assigned order queue

Use route groups and components only where they improve clarity. Do not create placeholder routes that have no working purpose.

## 6. Data and state model

Use typed local demo data. Keep IDR values as integers.

Core types:
- Product: id, slug, name, category, description, includedItems, image, priceIdr, availability, terms, optional variants.
- DemoOrder: id, orderNumber, buyerContact, items snapshot, totalIdr, paymentMethod, paymentState, orderStatus, assignedSellerId, createdAt, updatedAt, timeline, fictionalDeliveryNote.
- DemoSeller: id, displayName.
- WalletLedgerEntry: id, direction, amountIdr, reason, reference, createdAt.

Order statuses retain the PRD vocabulary:
- `awaiting_payment`
- `paid`
- `processing`
- `completed`
- `cancelled`
- `expired`
- `refunded`

Main path: `awaiting_payment → paid → processing → completed`.

Demo transitions must still reject arbitrary jumps. Unpaid, cancelled, and expired orders cannot be assigned to seller fulfilment. Every local transition records a timestamp, previous status, next status, actor label, and optional note. Demo events are not a production audit log.

Payment states must be represented separately from order status. A user clicking a demo confirmation control only changes local demo state and must never be described as verified real payment.

Persist only non-sensitive demo data in localStorage. Provide safe parsing, versioned storage keys, and a reset-to-seed action. Do not store real credentials, secrets, or actual customer information.

## 7. Visual direction

Use the fixed palette:
- Mist: `#CFDBD5`
- Ivory: `#E8EDDF`
- Gold: `#F5CB5C`
- Ink: `#242423`
- Charcoal: `#333533`

Art direction: product-led digital game shop; confident, readable, practical; clear hierarchy; deliberate spacing; strong product imagery; solid surfaces; restrained borders; purposeful focus and hover states.

Hard constraints:
- No emoji in interface text, controls, notifications, or placeholders.
- Use consistent, accurate Lucide icons.
- No explanatory parenthetical phrases in UI copy.
- No generic purple/blue gradient system, random glow, purposeless glassmorphism, arbitrary badges, or repeated template sections.
- No invented ratings, reviews, customer counts, guarantees, or delivery promises.
- Use clearly identified sample product content and neutral placeholders if approved product imagery is not available.
- No horizontal overflow or clipped controls.
- Respect reduced-motion preferences and provide visible keyboard focus.

SENOVSHOP is a broad UX reference only. Do not copy its source, branding, copy, images, or distinctive assets.

## 8. Responsive and accessibility requirements

Verify layouts at 360px, 390px, 768px, 1024px, and 1440px. Navigation, catalogue, checkout, dialogs, order tables, and forms must adapt to touch and desktop use. Use semantic elements, labels, keyboard-operable controls, sufficient contrast, and visible focus states.

## 9. Error and empty states

Provide useful states for:
- Empty catalogue/search results.
- Product unavailable.
- Invalid or missing contact value.
- Insufficient demo wallet balance.
- Missing or unknown order reference.
- Invalid order transition.
- Empty admin/seller queues.
- Local storage unavailable or invalid persisted data.
- Reset confirmation and completion.

Every interactive control must perform a real local action or be visibly disabled. Avoid dead links and inert buttons.

## 10. Security and honesty

- Demo role selection is not authentication or authorization.
- Do not expose or fabricate payment credentials, QRIS data, customer data, or delivery secrets.
- Never imply a demo payment has been received in the real world.
- Do not add real provider endpoints or secret configuration.
- Keep all environment files ignored. Never commit `.env`, `.env.*`, or real secrets. Avoid environment variables entirely for this mock-only milestone unless a documented technical need arises.
- Before every commit, inspect staged paths and verify no environment files or secrets are staged.
- Only use fictional products and data the store is authorized to distribute.

## 11. Acceptance criteria

- Buyer can browse/search/filter sample products and open details.
- Buyer can complete the local checkout flow with a valid demo contact value.
- QRIS and wallet simulations are clearly labelled and cannot collect money.
- A local order number is created and can be looked up.
- Demo order data survives refresh and can be reset.
- Admin can search/filter orders and assign eligible paid orders to a seller.
- Seller can process and complete assigned orders using valid transitions.
- Timeline reflects each transition.
- No unpaid, cancelled, or expired order enters seller fulfilment.
- Responsive checks pass at the five specified widths with no horizontal overflow.
- Loading, empty, error, disabled, and success states are covered where applicable.
- Lint, typecheck, tests, and production build pass; report only commands actually run.

## 12. Production follow-up

After the demo is reviewed, production work must return to the full PRD: Supabase Auth/PostgreSQL, server-side authorization and RLS, HypeTopup integration based on current official documentation, verified/idempotent QRIS callbacks or status checks, immutable wallet ledger and atomic debit, protected buyer order lookup, private delivery details, notifications through a selected provider, audit logs, and production deployment. Unresolved PRD decisions must be confirmed rather than invented.
