# Data model principles

This is the logical model. Concrete migrations are introduced module by module and tested before deployment.

## Core entities

### Identity
- users: one identity for customers and administrators.
- roles/permissions: explicit authorization, with Filament panel access protected by middleware and policies.
- security_events: relevant account security events.

### Merchant attribution
- merchants: one active first-party CFOREX merchant in the initial release.
- products and order_items reference merchant_id.
- No seller application, profile editor, seller routes, payout, or commission tables are operational initially.
Merchant attribution is not tenant isolation. Future sellers require scoped authorization and legal/financial workflows.

### Catalog
- products: stable identity, type, status, public identifiers, merchant attribution.
- product_translations: unique product + locale; localized title, summary, description, slug, SEO metadata.
- categories and product_category.
- product_platforms: MT4, MT5, TradingView, web, and future approved platforms.
- product_prices: integer minor-unit amount, ISO 4217 currency, active period, and optional context.
- product_license_policies: default policy; a snapshot is copied to each order item.

### Releases and files
- product_releases: immutable version, channel, status, changelog, compatibility rules, published_at.
- product_artifacts: private object key, original filename, MIME type, size, SHA-256, scan status, release link.
- download_grants: scoped, expiring authorization for user and entitlement.
- download_events: append-only audit of outcomes.

### Commerce
- carts and cart_items.
- orders: customer, status, currency, totals, billing/tax snapshot, timestamps.
- order_items: product, merchant, product release/entitlement basis, quantity, unit amount, discount/tax snapshots, line total, license-policy snapshot.
- refunds: amount, currency, reason, provider state, references.

### Payments and audit
- payment_intents and payment_attempts.
- payment_webhook_events: provider + unique event ID, processing state, payload hash, sanitized metadata.
- ledger_entries: append-only movements for receipts, revenue, fees, refunds, chargebacks; corrections are compensating entries.
- audit_events: actor, action, subject, timestamp, request/correlation ID, redacted metadata.

### Licensing
- licenses: entitlement, order item, user, product, policy snapshot, status, validity.
- license_secrets: keyed hash only; never raw secret.
- license_activations: platform, account login, account server, optional terminal fingerprint, state, timestamps.
- license_grants: signature metadata, key ID, issue/expiry/offline-grace timestamps.
- license_events: append-only activation, validation, transfer, expiry, suspension, revocation history.

## Integrity rules
1. Use UUID/ULID public identifiers to avoid exposing sequential IDs; internal FK strategy must be consistent.
2. Money is integer minor units plus ISO 4217 currency. Never use float/double for money.
3. Enforce invariants with foreign keys, unique/check constraints, and indexes.
4. Persist UTC timestamps; convert only for display.
5. Keep orders, payment events, ledger entries, license events, and audit events immutable/retained under policy.
6. Snapshot title, SKU, merchant, price, currency, tax basis, and license terms into order items.
7. Payment retries/webhooks must never issue duplicate entitlements.
8. Index status/timestamp queries, localized slugs, provider event IDs, license hashes, and activation lookup keys.
9. Do not use polymorphic ownership for financial records when a concrete FK is practical.
10. Future merchant-scoped authorization must be explicit; merchant_id alone never grants access.
