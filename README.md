# Outlands K3s Backups

Outlands K3s Backups documents an administrator-operated recovery workflow for a SQLite-backed K3s cluster. This repository hosts the [application homepage](index.html) and [privacy policy](privacy.html).

## Backup and verification

1. A daily timer starts a consistent SQLite snapshot. The service encrypts the snapshot and its matching K3s server token on the source host.
2. The uploader sends the encrypted archive to the administrator's private Google Drive folder, reads the archive back, and verifies its SHA-256.
3. The read-only Codex overview reports the latest verified receipt and the next scheduled run.

## Verified milestones

- **First unattended backup passed.** The system timer started the snapshot and upload. Google Drive independently reported a SHA-256 and byte count that matched the local receipt, with access limited to the owner.
- **Isolated restore rehearsed.** An earlier encrypted backup passed SQLite integrity, isolated K3s API readiness, an authenticated namespace read, and a match against the original public cluster CA. That restore result applies to the earlier archive.

Backup archives, recovery credentials, and operational receipts are kept private.

## Practice with fictional data

Use the Blueprint's [control-plane restore readiness preview](https://github.com/TheOutlandsDev/outlands-private-workspace-blueprint/blob/92c1b232f15a80001bad9fd8d5eb453a6abe13d9/examples/k3s-control-plane-restore-readiness-preview/README.md) to practice checking backup and restore evidence.
The [backup key retirement readiness preview](https://github.com/TheOutlandsDev/outlands-private-workspace-blueprint/blob/92c1b232f15a80001bad9fd8d5eb453a6abe13d9/examples/k3s-backup-key-retirement-readiness-preview/README.md) covers key-retirement evidence with fictional inputs.
Both exercises use disposable fixtures.
