# ADR 0001: Platform stack

- Status: accepted
- Date: 2026-12-27

## Decision
Use Laravel 13 on PHP 8.4; React 19 + TypeScript + Inertia 3 for the public storefront and customer area; PostgreSQL as the system of record; Redis for cache/queues; private S3-compatible object storage for binaries.

## Context
The product has catalog, checkout, payment, licensing, delivery, customer account, and admin workflows. The main complexity is business integrity and workflow orchestration, not CPU-heavy numerical work.

## Consequences
The app remains a modular monolith. Laravel provides the application foundation and React is limited to user-facing storefront/account screens. Backend routes, policies, and data loading remain server-owned through Inertia. If measured workloads later justify Go or Rust services, extract them behind existing module contracts rather than redesigning commerce.
