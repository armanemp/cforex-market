# Module boundaries

This is a modular monolith: logical modules in one Laravel application, not separate deployables.

## Identity and access
Owns users, authentication, verification, password reset, MFA policy, roles, permissions, and administrative access. Use one user identity across storefront, customer account, and Filament. Initial roles are customer and administrator. Do not expose vendor registration or seller roles in the first release.

## Catalog
Owns products, product types, platforms, categories, tags, product translations, publication status, pricing references, and product metadata. Product types include indicator, Expert Advisor, script, utility, and other approved trading tools. Only published and purchasable products are public.

## Product releases and delivery
Owns immutable product releases, uploaded artifacts, checksums, compatibility metadata, release notes, download grants, and download audit events. A published binary is never overwritten; a correction creates a new release.

## Commerce and orders
Owns carts, checkout, orders, order items, price snapshots, tax snapshots, cancellations, and refunds. Each order item records exactly what was bought, its merchant, price/currency, entitlement basis, and license policy snapshot.

## Payments and accounting
Owns provider-neutral payment intents, attempts, provider references, verified webhook inbox records, refunds, and append-only financial ledger entries. Gateway-specific SDKs and payloads stay inside adapters.

## Licensing
Owns license policies, entitlements, license secrets, activations, signed grants, revocations, and audit events. An entitlement is linked to its originating order item. The server is authoritative.

## Customer account
Provides read-oriented services for order history, downloads, licenses, receipts, profile, and support. It does not duplicate commerce or licensing rules.

## Localization and content
Owns supported locales, locale activation, product translations, static copy, and SEO metadata. English is the source locale; translations must not change features or page structure.

## Administration
Filament is a presentation and operations layer over the modules. Filament resources call application services and policies. They do not own business state transitions.

## Future seller capability (disabled)
A later phase may add seller applications and verification, seller-scoped catalog access, seller dashboard, commission plans, settlement balances, payout requests, KYC/KYB, disputes, reserves, and tenant isolation. None of these is exposed in the initial release.
