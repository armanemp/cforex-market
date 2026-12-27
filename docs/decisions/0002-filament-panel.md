# ADR 0002: Filament for administration

- Status: accepted
- Date: 2026-12-27

## Decision
Use the released Filament 5 PHP Panel Builder (classic Livewire-based package) as the long-term internal administration framework.

Do not use the separately documented experimental Filament for Laravel PHP Inertia implementation as the production baseline while it is explicitly unreleased and without compatibility guarantees.

## Context
The admin interface needs CRUD resources, schemas/forms, tables, filters, actions, widgets, operational dashboards, and permission-aware workflows. The released Filament Panel Builder is designed for this use case and supports multiple panels.

## Rules
- Filament is a permanent presentation and operations layer, not a disposable prototype.
- Domain rules and state transitions live in Laravel services.
- Filament resources call those services and apply Laravel policies.
- Filament is not the public storefront framework.
- One authenticated user model is shared across storefront, customer account, and admin.
- Admin panel access is restricted by explicit authorization and MFA policy.
- Avoid plugins unless they provide a real, maintained capability absent from core.

## Consequences
The public app uses React/Inertia and admin uses Filament/Livewire in the same Laravel application. Their assets/routes are isolated and tested so styles and frontend dependencies do not leak across surfaces.
