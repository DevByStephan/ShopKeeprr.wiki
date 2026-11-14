# Operations

A store is a running system. Operations is the routine that keeps it trustworthy: updates, backups, logs, scheduled work and a staging path for changes.

## Weekly routine

- Review new orders, refunds and failed payments.
- Check low-stock products.
- Read the application log for repeated errors.
- Confirm the latest backup exists and is readable.
- Review admin and seller accounts.
- Check disk space and upload growth.
- Test the checkout path after any configuration change.

## Monthly routine

- Apply core and dependency security updates on staging first.
- Review payment provider payouts and refunds.
- Review tax and shipping rules for changes.
- Export or archive records your accountant needs.
- Test a restore on a copy, not only the live site.
- Review installed modules and remove unused ones.
- Rotate credentials that have been shared or exposed.

## Updates

ShopKeeprr 1.1 includes signed update tooling, but updates may be disabled by default until the vendor manifest host is configured. When enabled:

1. Read the release notes and compatibility warnings.
2. Take an independent backup.
3. Check module compatibility.
4. Update staging first for a risky release.
5. Do not start a second update while one is running.
6. Verify checkout, email and admin login after the update.

The updater creates a database and file backup before applying a release and can roll back. A rollback also removes orders and other data created after the update, so export anything you must keep. See [Backups and restore](Backups-and-Restore).

## Maintenance mode

Maintenance mode makes the storefront return a 503 while administrators can still reach the update screen and login. Use it for file replacement, migrations and restore. Tell customers in advance if the window is long.

If a process dies during maintenance, the site can stay offline. Know how to remove the maintenance lock or run the artisan up command; do not delete files blindly. See [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## Scheduled work

Some features need the Laravel scheduler:

```bash
php artisan schedule:run
```

Add it to the host cron every minute, or the closest interval the host allows. Confirm scheduled commands actually run; a cron entry that silently fails is worse than no cron because it creates false confidence. The exact schedule depends on installed modules and store features.

## Logs

- Application log: `storage/logs/laravel.log`.
- Web server and PHP error logs: provided by the host.
- Payment webhook logs: provider dashboard and application records.
- Update/backup run records: admin screens and storage.

Do not paste a full log into a public issue without redacting emails, tokens, IP addresses and customer data. Rotate or prune logs so they do not fill the disk.

## Staging

A staging copy is the single best operational investment. It lets you test:

- Core updates.
- Module installs and updates.
- Theme changes.
- Payment and email configuration.
- Tax, shipping and coupon changes.
- Restore procedures.

Use a separate database and a `noindex` staging domain. Do not point staging at the live payment provider or send real customer email. Copy production data only when necessary, and protect it with the same care.

## Data retention

Decide how long to keep:

- Orders and invoices (often set by tax law).
- Abandoned carts.
- Contact form submissions.
- Analytics and logs.
- Backups.
- Customer accounts and marketing consent.

Delete or anonymize what you no longer need. A backup is not an archive; it is a copy of everything, including data you meant to delete.

## Incident routine

If something breaks:

1. Stop making changes.
2. Put the store in maintenance if checkout is unsafe.
3. Preserve logs and the current state.
4. Identify the last known good backup.
5. Fix on a copy or restore on a copy first.
6. Communicate with customers honestly.
7. Write down what happened and what changed.

Do not “fix” a live database by guessing. A wrong SQL statement can turn a small outage into a data-loss incident.

## 2.0 operations roadmap

The 2.0 release adds a System Health page, a Backup and Restore Center and single-module marketplace updates. These are **planned**, not shipped in 1.1. See [Roadmap](Roadmap), [System health](System-Health), [Backups and restore](Backups-and-Restore) and [Marketplace updates](Marketplace-Updates).
