# Roadmap

The roadmap begins with a first-party single-seller store. Multi-vendor functionality is a later product phase, not a hidden toggle.

## Phase 0 — foundation
- Confirm architecture and decision records.
- Generate Laravel 13 + React/Inertia starter app.
- Install stable Filament 5 PHP/Livewire Panel Builder.
- Configure PostgreSQL, Redis, Docker development, CI, formatters, static analysis, and tests.
- Establish module boundaries, authorization conventions, audit logging, and localization foundation.

## Phase 1 — catalog and storefront
- Product types and platforms.
- Categories, product translations, SEO metadata, and search.
- Product media and private artifact upload pipeline.
- Immutable product releases and compatibility metadata.
- Public listing and product detail experience.

## Phase 2 — accounts and commerce
- Customer registration, email verification, profile, and account security.
- Cart, checkout, orders, and immutable order items.
- Provider-neutral payment adapter and verified webhook inbox.
- Receipts, refunds, and payment reconciliation.
- Confirm currencies and tax approach before production transactions.

## Phase 3 — licensing
- License policies and purchase-time snapshots.
- License issuance and secure key display.
- MT4/MT5 account activation.
- Signed grants and public-key verification.
- MT5 indicator companion License Agent.
- Offline grace, safe expiry, strategy-tester policy, revocation, and audit history.

## Phase 4 — delivery and support
- Authorized downloads and expiring grants.
- Update entitlements and release notifications.
- Customer license/download dashboard.
- Support, refunds, and operational admin workflows.
- Backup restore drill and security review.

## Phase 5 — launch readiness
- Legal pages, privacy/retention policy, terms, and refund policy.
- Payment provider production verification.
- Load tests, monitoring, alerts, and incident runbooks.
- Accessibility, SEO, localization, and browser/device QA.
- Production deployment and rollback rehearsal.

## Phase 6 — optional marketplace expansion
Only after explicit approval:
- seller application and verification;
- seller role, scoped permissions, and dashboard;
- merchant-specific product ownership;
- commission and settlement ledger;
- payout provider integration and KYC/KYB;
- dispute, reserve, refund, tax, and chargeback rules;
- tenant-isolation and security assessment.
