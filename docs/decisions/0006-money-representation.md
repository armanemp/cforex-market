# ADR 0006: Exact money representation

- Status: accepted
- Date: 2026-12-27

## Decision
Represent all money as integer minor units plus normalized ISO 4217 currency. Never use floating-point values for prices, discounts, taxes, fees, refunds, or ledger entries.

## Context
The marketplace may support multiple currencies and providers with differing amount formats. Floating-point arithmetic can introduce rounding and reconciliation errors.

## Consequences
Catalog prices are exact and currency-specific. Orders and order items snapshot amount, currency, rounding policy, and tax basis at checkout. Provider adapters explicitly map internal minor units to provider units.
