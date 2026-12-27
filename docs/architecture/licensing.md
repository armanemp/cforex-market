# Licensing design

Licensing is a first-party platform capability for products distributed directly through CFOREX. The server is authoritative for purchase entitlement, activation limits, validity, transfer, and revocation. Clients verify signed grants and report the runtime identity they can observe.

## Policy dimensions
Per product: perpetual or time-limited entitlement; maximum activations/accounts; transfer rules and cooldown; supported platform/build; update entitlement; strategy-tester policy; online validation cadence; offline grace duration. The policy attached to an order item is an immutable purchase-time snapshot.

## MT4/MT5 identity
Bind primarily to trading account login and broker/server identity. Hardware fingerprint can be a secondary signal, never the sole binding, because VPS replacement and terminal reinstallations are normal. Never ask for a trading password, investor password, broker credential, or API secret.

## Key handling
Generate high-entropy license keys with a cryptographically secure random source. Show raw key only at issue/rotation. Store only a keyed HMAC-SHA-256 digest using a versioned server-side pepper. Compare in constant time. Never store raw keys or ordinary unsalted hashes. Rate-limit activation and validation endpoints.

## Signed grants
The server issues compact signed grants with entitlement ID, product, platform, account/server identity hashes, issue/expiry/offline-grace times, policy version, token ID, and signing-key ID. Use an asymmetric signature scheme supported by both server and terminal client (Ed25519 where supported). Private signing keys remain in a secret manager or protected runtime; public verification keys may be embedded in compiled products. Never put signing private keys, hash peppers, payment secrets, or privileged API tokens in EX4/EX5 binaries.

## Indicator networking
MQL5 WebRequest is synchronous and is not callable directly from custom indicators; it is available to Expert Advisors and scripts. Indicators that require online activation therefore need an approved companion mechanism, such as a CFOREX License Agent EA or MQL5 service, which obtains a signed grant and makes it available in a terminal-scoped shared location. The indicator verifies the grant signature locally. The agent has no trading permissions.

EAs may call the license API directly but use the same signed-grant format and claims.

Important distribution constraint: MetaQuotes Market rules prohibit products distributed through the MQL5 Market from integrating third-party sales, accounting, license-control, or update-management systems. Do not submit a CFOREX-custom-licensed build to MQL5 Market unless the relevant rules explicitly permit the design. Keep the CFOREX-direct distribution path separate from any Market-compliant build and verify current platform rules before publishing. See https://www.mql5.com/en/market/rules and https://www.mql5.com/en/docs/network/webrequest.

## Offline and failure behavior
Network loss must not immediately disable a paid product. Use a policy-defined offline grace period. When that period expires, stop protected new actions safely. An Expert Advisor must not open new trades while unauthorized, and must never force-close existing customer positions solely because licensing failed.

Strategy Tester behavior must be explicit because WebRequest is unavailable in the tester. Use a signed local tester entitlement or dedicated tester policy; do not make a live license silently bypassable.

## API operations
Activate, validate/refresh, transfer/deactivate, revoke, and check product/platform compatibility. Mutations are authenticated, rate-limited, idempotent where possible, and audited. Error responses must not reveal whether a guessed license key or account exists.

## DRM limits
No client-side DRM can guarantee prevention of copying or reverse engineering. The goal is to raise the cost of abuse, bind legitimate access to purchases, support revocation, and provide auditable customer support.
