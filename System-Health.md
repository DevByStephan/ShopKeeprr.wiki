# System health (2.0 draft)

**Status: DRAFT.** The System Health page is planned for ShopKeeprr 2.0. It is not in 1.1.0.

## Purpose

Give an administrator a clear, honest picture of the store before they update, import or restore. Health is not a vanity score; it is a set of checks with remediation.

## Planned checks

| Group | Examples |
| --- | --- |
| Application | Version, environment, debug mode, maintenance mode, cache/config state, log size, pending migrations. |
| Runtime | PHP version/extensions, `proc_open` availability, memory/execution limits. |
| Database | Connection, driver/version, SQLite integrity, table count, migration state, size. |
| Storage | Free disk, backup/upload writability, estimated backup size vs free space. |
| Commerce | Product/order counts, low stock, failed orders, recent payment/webhook errors. |
| Operations | Last successful backup, last verified restore point, last scheduler run, last module update. |
| Security | HTTPS, debug off, exposed installer/`.env` checks, default admin email warning, secure cookies. |

## Status bands

- **Healthy** — no critical failures; warnings may still be listed.
- **Attention** — warnings that should be fixed; backups may proceed with acknowledgement.
- **Critical** — a data/backup/security check failed; backup and restore are blocked.
- **Unknown** — the check could not run; treated as attention, never healthy.

## Charts

Server-rendered inline SVG/CSS, not a CDN chart library. Planned:

- Orders per day (30 days; 7/30 toggle).
- Revenue per day.
- New customers per day.
- Average order value sparkline.
- Low-stock count.
- Health status history.

Every chart has an accessible data table. No customer PII is shown.

## Snapshots

`health_snapshots` stores the check results, metrics, status and app version. A daily snapshot is taken by the scheduler; if the scheduler has not run, the first admin visit can capture an on-demand snapshot, labelled as such. MVP retention is 30 days.

Every backup records the health snapshot used for its gate. A backup created from a critical/unknown state cannot become a restore point.

## Diagnostics export

An authenticated, `no-store` export with app/PHP/driver versions, check results, recent redacted errors and counts. It excludes passwords, keys, session IDs, customer PII and `.env` values. It never includes a database dump.

## Why this matters

A backup taken while the database is unhealthy may preserve the problem. A health check that always says “healthy” is worse than no check. The page should make the next action obvious: fix disk space, run migrations, clear a failed job, take a backup, or stop.

## Not in 2.0

External uptime monitoring, paging, APM, log shipping and 90-day trends. Those are later work.
