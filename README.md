# CFOREX Market

A first-party digital marketplace for professional trading software, starting with CFOREX's own MetaTrader indicators and Expert Advisors.

## Product direction

- **Current model:** single-seller. Only CFOREX creates, owns, publishes, and sells products.
- **Future model:** merchant attribution is part of the domain model, but public seller onboarding, seller dashboards, vendor permissions, commissions, and split payouts are disabled.
- **Product scope:** indicators, Expert Advisors, scripts, utilities, and later other approved trading platforms.
- **Core capabilities:** catalog, checkout, provider-neutral payments, secure digital delivery, product releases, and first-party licensing.

## Technology baseline

- Laravel 13 on PHP 8.4
- React 19 + TypeScript + Inertia 3 for storefront and customer account
- Stable Filament 5 PHP/Livewire Panel Builder for permanent internal administration
- PostgreSQL, Redis, and private S3-compatible object storage
- Modular monolith first; extract a service only when evidence justifies it

Important: the production baseline is the released PHP/Livewire Filament Panel Builder. Do not use the separately documented experimental Filament for Laravel PHP Inertia implementation.

## Repository status

The initial architecture, security rules, data model, and architecture decisions are being established before generating framework internals. This repository is not yet a runnable Laravel application. The next implementation step is to generate the official Laravel 13 React starter application, install the released Filament 5 panel builder, add the first migrations, and run the test/build pipeline.

## Documentation

- [Architecture overview](docs/architecture/overview.md)
- [Module boundaries](docs/architecture/modules.md)
- [Data model](docs/architecture/data-model.md)
- [Security baseline](docs/architecture/security.md)
- [Licensing design](docs/architecture/licensing.md)
- [Payments and accounting](docs/architecture/payments.md)
- [Digital delivery and releases](docs/architecture/digital-delivery.md)
- [Localization rules](docs/architecture/localization.md)
- [Development workflow](docs/development.md)
- [Roadmap](docs/roadmap.md)
- [Backup and restore](docs/operations/backup-and-restore.md)
- [Architecture decisions](docs/decisions/README.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

## Engineering rules

1. Never commit secrets, environment files, private signing keys, wallet keys, customer data, or paid product binaries.
2. Store money as integer minor units with an ISO 4217 currency code. Never use floating point for money.
3. Payment webhooks must be signature-verified, idempotent, replay-safe, and auditable.
4. Product binaries live in private object storage, never in the public web root or Git.
5. Every purchased entitlement must be traceable to an immutable order item.
6. Authorization is enforced in application policies/services, not only hidden UI controls.
7. Payment, licensing, and download operations must be transactional and auditable.
8. Keep presentation layers separate from domain rules.
9. Do not activate multi-vendor workflows without a deliberate product, legal, and financial decision.
10. No destructive database changes without a migration and backup plan.
