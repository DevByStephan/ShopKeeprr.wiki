# Database and CLI

This is a practical reference, not a full schema manual. Take a verified backup before any direct database work.

## Database

ShopKeeprr supports MySQL 8+ and SQLite. The schema includes tables for:

- Stores, users, customer tiers and vendors.
- Categories, products, variants, images, inventory movements and tier prices.
- Carts, orders, order items, payments, refunds and status history.
- Shipping zones/methods and tax rates.
- Coupons and coupon usage.
- Subscriptions, plans and events.
- Pages, storefront pages, settings and newsletter subscribers.
- Modules, update runs, marketplace connections and audit logs.
- Webhook events and store-mode switches.

Always use migrations for schema changes. Do not edit a production schema by hand unless you are executing a documented recovery procedure with a backup.

## SQLite

- Keep the database outside the public web root.
- Enable WAL mode for concurrent reads where appropriate.
- Back up with a SQLite-safe copy (`VACUUM INTO` or a checkpoint + copy), not a raw copy while writers are active.
- Avoid long write transactions.

## MySQL

- Use `utf8mb4`.
- Use `mysqldump --single-transaction --quick` for a consistent dump.
- Keep the database user limited to the store database.
- Test restore on a copy before relying on it.
- The planned 2.0 staged restore may require `CREATE DATABASE`/`DROP DATABASE`; if unavailable, use the CLI/manual restore path.

## Useful commands

Run from the application root with the correct PHP binary.

```bash
php artisan about
php artisan migrate --force
php artisan optimize:clear
php artisan schedule:run
php artisan shopkeeprr:install
php artisan shopkeeprr:update --check
php artisan shopkeeprr:update --status
php artisan shopkeeprr:update --rollback
php artisan shopkeeprr:orders:prune-abandoned
php artisan shopkeeprr:track
php artisan shopkeeprr:backup:verify {directory}
```

`shopkeeprr:track` sends the installation heartbeat; see [Security and privacy](Security-and-Privacy). Do not run it manually on a store that has opted out.

## Scheduled commands

The scheduler runs:

- `shopkeeprr:orders:prune-abandoned` hourly.
- `shopkeeprr:track` daily.

Add `php artisan schedule:run` to cron every minute. Confirm the commands actually execute; a cron entry without output can fail silently.

## Direct SQL rules

- Use a transaction for multi-step changes.
- Test on a copy.
- Back up first.
- Never run `DROP`, `TRUNCATE` or a mass `UPDATE` without a `WHERE` clause you have reviewed.
- Do not store plaintext secrets in settings.
- Do not change IDs or foreign keys to “fix” relationships.

## Recovery

If a migration fails, do not rerun it blindly. Read the error, check the migrations table, and restore the pre-change backup if the schema is inconsistent. The updater and backup tooling are designed to keep a rollback path; use it rather than improvising.

## 2.0

The planned Backup and Restore Center will add a backup manifest/verifier and a guarded restore. The foundation is started; there is no production restore UI yet. See [Backups and restore](Backups-and-Restore) and [Roadmap](Roadmap).
