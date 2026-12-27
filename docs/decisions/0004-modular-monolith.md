# ADR 0004: Modular monolith before microservices

- Status: accepted
- Date: 2026-12-27

## Decision
Build one Laravel application organized into explicit business modules. Use application contracts and domain events for module boundaries. Do not introduce separate deployables until a measured scaling, reliability, or security need justifies extraction.

## Context
Starting with multiple services multiplies deployment, authentication, observability, consistency, and local-development complexity before workload is known.

## Consequences
Transactions can protect cross-module operations such as payment confirmation and entitlement issuance. Licensing stays behind a stable application contract so it can later be extracted without coupling catalog and checkout to its internals.
