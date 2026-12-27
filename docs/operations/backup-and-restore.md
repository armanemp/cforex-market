# Backup and restore operations

## Backup scope
A recoverable CFOREX Market environment requires consistent recovery of:
- PostgreSQL database and migration state;
- private object storage containing product releases;
- deployment configuration and encrypted secrets (stored separately from Git);
- license-signing key material and key identifiers through a secure backup mechanism.

A database backup without product binaries is incomplete. Product binaries without matching database release metadata are also incomplete.

## Baseline policy
- Automated encrypted database backups.
- Point-in-time recovery where supported.
- Object storage versioning and lifecycle rules.
- Separate backup credentials and storage location.
- Recovery-point and recovery-time objectives documented before production.
- Alerts on failed backups and unusual backup size changes.
- Scheduled restore tests into an isolated environment.

## Restore procedure
1. Declare the recovery event and prevent new writes where necessary.
2. Restore PostgreSQL to a consistent point.
3. Restore or verify matching object storage versions.
4. Restore required key identifiers/signing material through the secret manager.
5. Verify artifact checksums, order/payment consistency, license validation, and download authorization.
6. Run health checks and smoke tests.
7. Reconcile payment provider events received during the recovery window.
8. Re-enable traffic and monitor queues, errors, and payment/license operations.

Never test recovery by overwriting production data. Record restore outcomes and update the runbook.
