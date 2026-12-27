# Security baseline

Security is enforced in application services and policies, not only in the UI.

## Application controls
- Enforce authorization in Laravel policies, gates, middleware, and application actions.
- Use CSRF protection and secure session-cookie settings.
- Validate all inputs on the server; frontend validation is usability only.
- Escape user content; sanitize rich text with an explicit allowlist.
- Rate-limit login, password reset, checkout, activation, license validation, and download endpoints.
- Require MFA for administrators; consider passkeys as a second method.
- Restrict Filament to authorized admin identities and re-authenticate high-risk actions.
- Use least-privilege DB, queue, storage, and deployment credentials.
- Disable debug in production and never expose stack traces to customers.

## Secrets
Never commit .env files, passwords, API keys, payment signing secrets, license peppers, license private keys, or customer data. Use a secret manager or encrypted deployment secrets. Rotate credentials and signing keys through a documented process. Separate dev, staging, and production credentials.

## Data protection
Collect only information needed for account, checkout, licensing, legal compliance, and support. Never collect broker or investor passwords. Encrypt sensitive data at rest where appropriate and always use TLS in transit. Define retention/deletion rules consistent with applicable law.

## Payment/file controls
Verify webhook signatures using raw bodies and make processing idempotent. Never fulfill from a redirect. Keep paid files private, scan uploads, reject archive traversal entries, and prevent object-key guessing. Do not fetch arbitrary URLs supplied by users.

## Auditability
Audit product publication and price changes, admin privilege changes, payment transitions, refunds, license activation/transfer/revocation, and download grants. Include actor, subject, action, timestamp, request ID, and redacted context. Never log secrets.

## Operations
Use HTTPS. Patch PHP, Node, Composer dependencies, images, and system packages. Run dependency and secret scanning. Back up PostgreSQL and object storage and test restores. Supervise queue workers. Publish a security contact before launch.
