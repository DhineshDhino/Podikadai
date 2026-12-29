# BACKLOG.md

Prioritized product and engineering backlog for **Podikadai**.

## Legend

- **Status:** `[ ]` Todo · `[-]` In Progress · `[x]` Done
- **Priority:** `P0` MVP / Critical · `P1` High · `P2` Medium · `P3` Nice-to-have

---

## Milestone 1: Project Setup & Architecture

- [ ] `P0` Finalize backend choice (Firebase Auth + Firestore vs. Node.js API + database) and payment provider
- [ ] `P0` Scaffold Next.js (App Router) + TypeScript + Tailwind CSS application
- [ ] `P0` Configure ESLint, Prettier, TypeScript strict mode, and test runner (Vitest / Playwright)
- [ ] `P0` Add `.gitignore`, `.env.example`, and baseline project README setup instructions
- [ ] `P0` Update `AGENTS.md` with exact directory layout and `dev` / `lint` / `test` / `build` commands
- [ ] `P1` Set up GitHub Actions CI for lint, typecheck, and build checks on pull requests

## Milestone 2: Product Catalog & Storefront

- [ ] `P0` Establish visual design system (typography, warm spice-inspired palette, mobile-first layout)
- [ ] `P0` Build landing/home page (hero banner, featured podis, traditional preparation story, footer)
- [ ] `P0` Define product & variant schema (title, category, pack weights `100g`/`250g`/`500g`, variant price, stock, ingredients, allergens, spice level, shelf life, images)
- [ ] `P0` Seed initial Podikadai catalog (e.g., Idli Podi, Paruppu Podi, Poondu Podi, Curry Leaves Podi, Sambar Powder, Rasam Powder)
- [ ] `P0` Build catalog listing page with category filters, spice-level filter, and search
- [ ] `P0` Build product detail page with pack-weight selector, ingredient/allergen details, and add-to-cart action

## Milestone 3: Shopping Cart & Checkout

- [ ] `P0` Implement persistent shopping cart (slide-over drawer and/or `/cart` page) with add, remove, and quantity controls
- [ ] `P0` Calculate subtotal, shipping fee / free-shipping threshold, and taxes accurately
- [ ] `P0` Build checkout page with delivery address form, contact phone/email, and order review
- [ ] `P0` Implement server-side order creation & price verification (prevent client-side price tampering)
- [ ] `P0` Integrate payment flow (online payment gateway and/or Cash on Delivery option)
- [ ] `P0` Build order confirmation page with order reference ID

## Milestone 4: Customer Accounts & Order Tracking

- [ ] `P1` Add customer authentication (Email / Google Sign-In / Phone OTP)
- [ ] `P1` Support guest checkout with optional post-checkout account linking
- [ ] `P1` Build customer profile with saved delivery addresses
- [ ] `P1` Build order history and order status tracking (`pending` → `confirmed` → `packed` → `shipped` → `delivered`)

## Milestone 5: Admin Dashboard & Inventory Management

- [ ] `P1` Set up role-based access control for admin users
- [ ] `P1` Build admin product & variant management (create/edit products, update prices, manage stock)
- [ ] `P1` Build admin order queue (view orders, filter by status, update fulfillment & tracking details)
- [ ] `P2` Add low-stock alerts and out-of-stock handling on storefront variants

## Milestone 6: Growth, Polish & Operations

- [ ] `P2` Add combo packs / tasting boxes and promotional coupon codes
- [ ] `P2` Add SEO metadata, OpenGraph social previews, and sitemap/robots configuration
- [ ] `P2` Add customer ratings and verified-buyer reviews
- [ ] `P2` Set up transactional order confirmation and dispatch notifications (email / WhatsApp)
- [ ] `P3` Add analytics, image optimization, and accessibility/Lighthouse audit pass
