# CFOREX Market

A first-party digital marketplace for professional trading software, beginning with CFOREX's own MetaTrader indicators and Expert Advisors.

## Product direction

- **Current operating model:** single-seller. Only CFOREX publishes and sells products.
- **Future capability:** the domain model is designed to support additional sellers later, but seller onboarding, seller dashboards, commissions, and split settlements are not enabled in the current release.
- **Product scope:** digital trading tools, including MetaTrader 4/5 indicators and Expert Advisors, with room for TradingView and other platforms.
- **Core differentiator:** a first-party licensing and secure digital-delivery system.

## Technology baseline

- Laravel 13 (PHP 8.3+; prefer PHP 8.4 for development and deployment)
- React 19 + TypeScript + Inertia 3 for the public storefront and customer experience
- Stable Filament 5 Panel Builder for the internal administration panel
- PostgreSQL as the system of record
- Redis for cache, queues, rate limiting, and short-lived coordination
- Private S3-compatible object storage for product packages
- Modular monolith first; extract a service only when evidence justifies it

> Filament means the released PHP / Livewire Panel Builder. Do not use the experimental filament/laravel Inertia implementation for the production baseline.

## Repository status

This repository is being bootstrapped. The architecture and decision records are maintained before feature implementation so that schema and security choices are explicit. The generated Laravel application, lockfiles, migrations, tests, and CI checks will be committed in subsequent implementation steps.

## Documentation

- [Architecture overview](docs/architecture/overview.md)
- [Module boundaries](docs/architecture/modules.md)
- [Data model](docs/architecture/data-model.md)
- [Security baseline](docs/architecture/security.md)
- [Licensing design](docs/architecture/licensing.md)
- [Payments and accounting](docs/architecture/payments.md)
- [Digital delivery and versioning](docs/architecture/digital-delivery.md)
- [Localization](docs/architecture/localization.md)
- [Development workflow](docs/development.md)
- [Roadmap](docs/roadmap.md)
- [Architecture decisions](docs/decisions/)

## Non-negotiable engineering rules

1. No secrets, production credentials, private signing keys, wallet keys, or customer data in Git.
2. Store money as integer minor units with an ISO 4217 currency code. Never use floating-point amounts.
3. Payment webhooks must be signature-verified, idempotent, replay-safe, and auditable.
4. Product binaries live in private object storage, never in the public web root or Git.
5. Every purchased product version and license entitlement must be traceable to an order item.
6. Authorization is enforced in application policies/services, not only hidden UI controls.
7. Keep payment, licensing, and download operations transactional and auditable.
8. Keep the public storefront, customer account, and Filament admin presentation layers separate from domain rules.
9. Do not activate multi-vendor workflows until a deliberate product and legal decision is made.
10. No destructive database changes without a migration plan and backup strategy.
