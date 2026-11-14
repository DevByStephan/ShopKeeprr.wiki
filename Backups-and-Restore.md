# Backups and restore

A backup you have never restored is a hope, not a recovery plan. This page separates what 1.1 does today from the 2.0 Backup and Restore Center, which is still in development.

## What to back up

At minimum:

- The database (MySQL dump or SQLite file).
- `.env` (contains the application key and credentials; store it securely).
- `storage/app/` (application files, theme backups, logs if needed).
- `public/uploads/` (product and merchant media).
- `modules/` if you installed modules from outside the release package.
- A copy of the release version and any custom theme overrides.

Do not rely on the host's “daily backup” without checking what it includes and how to restore it. A database-only snapshot is not a full store recovery.

## 1.1: what exists today

The core updater creates a database and replaced-file backup before applying a signed release, and can roll back. That is an **update rollback**, not a general backup center.

For a full manual backup:

1. Put the store in maintenance mode if a consistent file copy matters.
2. Dump the database with the provider's tool (`mysqldump --single-transaction` for MySQL, or a SQLite-safe copy).
3. Archive `.env`, `storage/app/`, `public/uploads/` and `modules/`.
4. Record the app version, PHP version and database driver.
5. Encrypt or restrict the archive; it contains customer data.
6. Copy it off-server.
7. Verify the archive opens and the database dump is complete.

Do not store backups only in `public/` or anywhere a browser can download them.

## Manual restore (1.1)

Restore on a copy first whenever possible.

1. Put the store in maintenance mode.
2. Take a **pre-restore** backup of the current state.
3. Confirm the backup's app version matches the code you will run.
4. Restore the database.
5. Restore files.
6. Clear caches and reconnect.
7. Verify admin login, storefront, product page and checkout.
8. Bring the store back online.

If the restore fails, stay in maintenance and use the pre-restore backup. Do not delete the failed backup; it may contain the only copy of the data.

## 2.0 Backup and Restore Center (draft)

The 2.0 plan adds:

- Health-gated backup creation.
- A manifest with sizes, SHA-256 hashes, table counts and a health snapshot.
- Database and content payloads.
- Verification before a backup becomes a restore point.
- Retention, download and delete.
- A guarded restore with a mandatory pre-restore backup.
- Staged SQLite restore and staged MySQL restore with atomic table rename.

The manifest/verifier and a disposable destructive restore harness have started in the 2.0 source. There is **no production restore UI yet**. The implementation note lives with the 2.0 platform plan; see the [Roadmap](Roadmap) for the current status.

### Safety rules for the future UI

- A backup is not a restore point until its manifest, checksums and database integrity pass.
- A backup created from a critical health state cannot be promoted.
- Restore requires a verified pre-restore backup.
- The store goes into maintenance before any live data is replaced.
- MySQL restore uses a staging database and a single atomic rename; if the account lacks privileges, the web restore refuses rather than dropping live tables.
- A failed restore stays in maintenance and offers rollback, not a silent retry.
- Interruptions are expected and must be recoverable.

## Restore drills

A drill is a restore performed on a copy, with a timer and a checklist. Do this before you need it:

1. Copy the latest backup to a disposable host.
2. Install the matching ShopKeeprr version.
3. Restore the database and files.
4. Verify products, orders, customers, admin login, storefront and checkout.
5. Record how long it took and what failed.
6. Fix the procedure, not just the copy.

Run a drill after changing hosts, payment providers or backup tools. A drill that only restores the database is not a full drill.

## Backup security

Backups are a copy of your customer data. Treat them as sensitive:

- Encrypt at rest or use a provider with encryption.
- Restrict download access.
- Do not email a database dump.
- Do not put a backup in a public GitHub repository or issue.
- Delete old copies according to your retention policy.
- Keep at least one copy offline or in a different account.

## Recovery checklist

- [ ] Latest backup date/time known.
- [ ] Backup includes database, `.env`, uploads and modules.
- [ ] Archive opens and dump is complete.
- [ ] Off-server copy exists.
- [ ] Restore procedure written down.
- [ ] A restore has been tested on a copy.
- [ ] Pre-restore backup step included.
- [ ] Maintenance and customer communication plan ready.
- [ ] Who can authorize a restore is clear.
