# Architecture overview

## Product boundary
CFOREX Market is a first-party digital marketplace for trading software. The first release is intentionally single-seller: CFOREX is the only publisher and merchant. Customers discover products, purchase them, access downloads, receive updates, and manage licenses.

The domain model preserves merchant attribution for a future marketplace, but there is no public seller registration, seller dashboard, seller role, commission workflow, split settlement, or payout process in the first release.

## Technology baseline
- Backend: Laravel 13 on PHP 8.4.
- Public storefront and customer area: React 19, TypeScript, Inertia 3.
- Administration: stable Filament 5 PHP Panel Builder (Livewire).
- Database: PostgreSQL.
- Cache, queues, rate limits, and coordination: Redis.
- Product binaries: private S3-compatible object storage.
- Local development: Docker Compose.
- Architecture: modular monolith.

Filament here means the released PHP/Livewire Panel Builder. Do not use the separately documented experimental Filament for Laravel PHP Inertia implementation as the production baseline.

## Layers
1. Presentation: public React/Inertia pages, customer account, Filament admin, and versioned API.
2. Application: use cases such as PublishProduct, PlaceOrder, ConfirmPayment, IssueLicense, ActivateLicense, and GrantDownload.
3. Domain: catalog, commerce, payments, licensing, delivery, identity, and localization rules.
4. Infrastructure: PostgreSQL, Redis, payment adapters, object storage, mail, cryptographic key provider, and observability.

Modules own their domain objects, application actions, policies, persistence mappings, and tests. Cross-module operations use application contracts and domain events, not direct access to another module's internals.

## Runtime
The web process handles requests. Queue workers perform email delivery, reconciliation, file scanning, notifications, and retryable operations. The scheduler checks expiry, stale payments, and cleanup. License validation starts inside the same deployable application but has a stable boundary so it can be extracted later if measured demand justifies it.

## Marketplace-ready, not marketplace-enabled
Create one internal merchant record for CFOREX. Products and order items reference it. Only authorized administrators can create, price, publish, and release products. Future seller enablement requires a separate legal, commercial, tax, payout, dispute, and tenant-isolation review; it must not be enabled by a flag alone.

## Non-functional requirements
Security by default; transactional integrity; UTC timestamps; exact money representation; auditability; restore-tested backups; structured logs and correlation IDs; automated tests, static analysis, dependency scanning, and a consistent localization model.
