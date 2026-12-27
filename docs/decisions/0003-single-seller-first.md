# ADR 0003: Launch as a single-seller store

- Status: accepted
- Date: 2026-12-27

## Decision
The initial release sells only CFOREX-owned products. There is no public vendor registration, seller dashboard, seller role, seller onboarding, commission calculation, seller balance, or payout process.

Create one internal merchant record for CFOREX and attribute products and order items to it. Keep attribution extensible, but do not implement tenant isolation or seller workflows until marketplace expansion is approved.

## Context
The current goal is to validate the first-party catalog, checkout, licensing, and delivery experience before adding third-party commercial and compliance complexity.

## Consequences
The first release can use a simpler admin and finance workflow. The database preserves merchant attribution so future seller support does not rewrite historical order ownership. Multi-vendor remains dormant and cannot be activated by configuration alone.
