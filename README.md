# Amma’s Fish Basket — Phase 1 prototype

Open `index.html` in a modern browser; no install or internet required. It is a self-contained HTML/CSS/JavaScript storefront prototype (not the final React/TypeScript stack). No account, network request, payment or real order is created. Cart and illustrative delivery choice are stored locally in the browser where storage is available.

Implemented: responsive layout, eight sample seafood products, category filters, regional-name search, details, CAD integer-cent pricing, cart quantity/remove/persistence, Canadian postal code format validation, illustrative N2 delivery prefixes and sample windows, delivery estimate and review. No actual delivery zone, tax policy, inventory, prices, or opening date is asserted. Illustrations are original placeholder vector graphics, not actual product photography. Demo dates use the browser's local date; production scheduling must use America/Toronto and server-side availability.

Next: validate business model (fresh/frozen, fixed/variable weight, preparation choices, service areas, branding, catalog, tax and policies). Migrate to React + TypeScript, implement Supabase product/variant/inventory/zone/slot/order data, RLS and owner admin, server-authoritative checkout, Stripe Canada, webhook idempotency, notifications, and Cloudflare Pages deployment only after authorization. No changes to existing Krivyo or client systems.

## GitHub Pages demo

- Live demo: https://abhishek7724.github.io/amma-fish-basket/
- Repository: https://github.com/abhishek7724/amma-fish-basket
- Published from the root of the `main` branch using GitHub Pages.

This public demo uses sample data only. It contains no credentials, customer records, backend connection, analytics, payment integration or order-submission endpoint. Cart and demo delivery selections stay in the visitor's browser. Do not enter confidential information.

The original Phase 1 `index.html` is preserved. `.nojekyll` allows direct static publishing without a Jekyll build. Future production work and integrations listed above remain pending.
