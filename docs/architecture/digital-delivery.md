# Digital delivery and releases

## Artifact storage
- Product packages live in private S3-compatible object storage.
- Never put paid binaries in the public web root or Git.
- Store object key, size, MIME, SHA-256 checksum, scan result, and release reference in PostgreSQL.
- Generate random object keys; never derive paths directly from uploaded filenames.
- Validate extension, MIME, size, archive structure, and malware scan before publication.

## Release lifecycle
A release moves through draft, scanning, approved, published, and retired. Published releases are immutable; a correction is a new release with a new version and checksum.

Record semantic version, platform, supported terminal/runtime range, channel (stable/beta/private), changelog, publication date, artifact checksums, and license/update compatibility.

## Upload pipeline
1. Admin requests a short-lived upload authorization.
2. Browser uploads to a quarantine bucket/prefix.
3. Queue validates file type/size/checksum, archive path safety, and malware scan.
4. Admin reviews compatibility and release notes.
5. Publication moves the artifact to its immutable private release location and records its checksum.

Never trust client-provided filename, MIME type, or checksum.

## Download authorization
Every download requires authenticated ownership of a qualifying paid order item, entitlement, or explicit audited admin override. Check authorization server-side for every grant. Use a short-lived signed URL to private storage or authenticated streaming. Scope grants to user, release, and expiry. Rate-limit and log download outcomes.

## Updates
Customers see only releases permitted by their entitlement. A time-limited update plan must be separate from the perpetual right to use an already purchased release. A new release must not retroactively revoke a purchased release.

## Recovery
Back up object metadata and binaries with versioning/retention. Test restoring a database and historical releases together; either one without the other is incomplete.
