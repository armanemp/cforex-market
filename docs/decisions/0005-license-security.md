# ADR 0005: Server-authoritative licenses with signed client grants

- Status: accepted
- Date: 2026-12-27

## Decision
The licensing server is authoritative for purchase entitlement, activation limits, expiry, transfer, and revocation. Clients receive policy-bounded signed grants, verified locally with an embedded public key.

License secrets are stored as keyed HMAC digests, not plaintext. Signing private keys and hash peppers are held outside the database and Git repository.

## Context
MetaTrader products need licensing that survives normal VPS changes and temporary network outages while discouraging casual unauthorized sharing. Account login and broker/server identity are the primary binding for MT4/MT5.

## Consequences
EA products may validate online directly. Indicators need a companion EA/agent or another approved transport because MQL5 WebRequest is not available directly to custom indicators. Strategy Tester policy and non-destructive expiry behavior must be explicit. DRM cannot guarantee prevention of reverse engineering.
