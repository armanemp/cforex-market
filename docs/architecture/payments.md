# Payments and accounting

All payment business logic is provider-neutral. Gateway SDKs and webhook payloads live behind adapters.

## First release
CFOREX is the only merchant. Checkout creates one internal payment intent and one or more provider attempts. There is no seller split payment, seller balance, payout, or automatic vendor settlement.

Select a production provider only after confirming company jurisdiction, customer countries, compliance requirements, supported currencies, chargeback/refund handling, and operating costs.

## Lifecycle
1. Recalculate products, discounts, tax basis, and totals server-side.
2. Create order and payment intent in a database transaction.
3. Create provider attempt with an internal idempotency key.
4. Customer completes provider-hosted or supported payment flow.
5. Provider webhook reaches a dedicated endpoint.
6. Verify signature and timestamp against the raw request body.
7. Record unique provider event ID; duplicate delivery is harmless.
8. Transition attempt and intent through validated states.
9. Mark order paid once and issue entitlements through an idempotent action.
10. Reconcile stale pending attempts against provider records.

A browser redirect or client-side success message is never proof of payment.

## State model
Use explicit states such as pending, requires_action, processing, succeeded, failed, cancelled, expired, partially_refunded, and refunded. Domain services validate transitions and write audit events.

## Money
Store amounts as integer minor units plus normalized ISO 4217 currency. Never use binary floating point. Snapshot amount, currency, rounding policy, discounts, fees, and tax basis at checkout. Currency conversion must record rate, source, timestamp, and rounding rule.

## Ledger
Use an append-only ledger. Correct mistakes with compensating entries, never by editing/deleting historical entries. Reconcile internal records against provider statements. Initial accounts cover receipts, sales, gateway fees, refunds, and chargebacks. Seller payable/payout accounts are future capabilities and remain dormant.

## Webhooks
Verify provider signature with the raw body; enforce timestamp tolerance where supported; unique index provider + event ID; persist verified inbox record before asynchronous processing; redact personal/payment-sensitive fields from logs.

## Refunds and disputes
Refund records link to original order and payment attempt. Refund cannot exceed refundable balance. Successful refund events trigger entitlement review according to purchase terms and applicable law; preserve historical receipts.

## Future marketplace settlement
Before external sellers are enabled, design merchant-of-record responsibilities, KYC/KYB, VAT/sales tax, payout timing, reserves, negative balances, disputes, chargebacks, and provider country coverage. Informal manual split balances are not acceptable accounting.
