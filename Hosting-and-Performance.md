# Hosting and performance

ShopKeeprr runs on ordinary PHP hosting. You do not need a container platform, a Redis cluster or a background worker for the core. You do need enough PHP memory, disk, database performance and operational discipline.

## Shared hosting

Shared hosting can work for a small store if the host provides:

- PHP 8.3+ with the required extensions.
- MySQL 8+ or a reliable SQLite path.
- HTTPS and a controllable document root.
- Writable `storage/`, `bootstrap/cache/` and `public/uploads/`.
- Cron for `php artisan schedule:run`.
- Enough memory and execution time for migrations and backups.
- Access to PHP and web server error logs.

Shared hosting may disable `proc_open` or restrict database privileges. The installer has a CLI fallback. The planned 2.0 MySQL restore may require staging-database privileges; if the host cannot provide them, restore remains a CLI/manual procedure. Do not weaken safety to fit a host.

## VPS or dedicated server

A small VPS gives more control: PHP-FPM, MySQL tuning, OPcache, backups and staging. You become responsible for OS updates, firewall, TLS renewal and monitoring. Use a managed database only if you understand the latency and backup model.

## PHP and OPcache

- Use PHP 8.3 or newer.
- Enable OPcache in production.
- Set `memory_limit` high enough for image handling and imports; 256M is a common starting point, not a universal answer.
- Set `max_execution_time` with backups and imports in mind, or run long jobs from CLI.
- Do not enable `display_errors` in production.

## Database

- MySQL 8+ with utf8mb4.
- Keep the database user limited to the store database.
- Monitor slow queries and table growth.
- Back up before schema changes.
- Do not run destructive SQL on a live store without a verified backup.
- SQLite is fine for a small store; use WAL mode and avoid concurrent writers.

## Front-end assets

The release package includes built assets. If you rebuild:

```bash
npm install
npm run build
```

Serve `public/build/` with long cache headers. Do not edit compiled assets by hand; rebuild from source.

## Images and uploads

Large images are the most common performance problem. Resize and compress before upload. Avoid serving multi-megabyte originals in product cards. Keep `public/uploads/` backed up and monitor its size.

## Caching

Use the cache configuration that matches the host. Clear compiled config, route and view caches after deployment:

```bash
php artisan optimize:clear
```

On production, cache configuration only after the environment is stable. A cached `.env` change will not take effect until the cache is cleared.

## Cron and long jobs

Add the scheduler:

```cron
* * * * * cd /path/to/store && php artisan schedule:run >> /dev/null 2>&1
```

For large backups, imports or restores, prefer CLI. A web request can hit a proxy or PHP timeout even when the work is still running. The 2.0 design uses a CLI path for large jobs and polls the run record.

## CDN and TLS

A CDN can help static assets and images. Do not cache authenticated admin pages or checkout responses. Terminate TLS at the edge or origin, but keep the application's `APP_URL` and trusted proxy settings correct.

## Scaling signs

- Product pages slow as the catalog grows: check indexes, image sizes and query counts.
- Admin slow: check reports, exports and large tables.
- Checkout slow: check payment provider latency and webhook processing.
- Disk full: uploads, logs and backups are the usual causes.
- Database locks: SQLite writer contention or long transactions.

Measure before changing infrastructure. A bigger server does not fix an unindexed query or a 12 MB hero image.

## Hosting checklist

- [ ] PHP version and extensions correct.
- [ ] Document root is `public/`.
- [ ] HTTPS and secure cookies.
- [ ] `storage/`, `bootstrap/cache/`, uploads writable.
- [ ] Cron scheduler running.
- [ ] OPcache enabled.
- [ ] Error logs accessible.
- [ ] Backups off-server and restore tested.
- [ ] Staging environment available.
- [ ] Disk and database growth monitored.
