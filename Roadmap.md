# Roadmap

## Current stable: 1.1.0

The free core is available from [download.shopkeeprr.com](https://download.shopkeeprr.com/). It includes four store models, four themes, the storefront builder, the module/marketplace system and signed update tooling.

## Next: 2.0 — 13 December 2026

**Status: DRAFT.** The five workstreams are fixed, but the scope is not approved for feature build until the open decisions are confirmed. Wiki pages describing 2.0 features are plans, not shipped behavior.

| Workstream | MVP |
| --- | --- |
| Admin Marketplace Update | Update checks, compatibility/release notes, verified single-module update and rollback, catalogue refresh. |
| System Health & Diagnostics | Health checks, status cards, 7/30-day SVG charts, redacted diagnostic export, health snapshot stored with backups. |
| Backup & Restore Points | Health-gated verified backups, manifest/checksums/integrity, retention, guarded restore, pre-restore rollback. |
| Language Updates | Installer-chosen **store-wide** language (English, Simplified Chinese, Traditional Chinese (Taiwan), French, Hindi) used by storefront, customer account, checkout and admin; changeable in Settings; per-admin override. |
| Product CSV Import | Products and variants, mapping, preview, dry run, create/update/upsert, duplicate SKU handling, error report. |

### Deferred to 2.0.x

- Hong Kong Traditional Chinese (`zh_HK`).
- Bulk module updates / “update all”.
- CSV image sideloading; image columns are reported as skipped.
- 90-day health charts and long-term health retention.
- Scheduled full-content backups, off-site backup replication and backup encryption.
- Marketplace dependency resolution.

**Not deferrable:** verified backup generation, destructive restore drills, a pre-restore backup, translation fallback, and all five workstreams.

### Schedule

| Date | Milestone |
| --- | --- |
| 14–16 Nov | Foundations: backup manifest/verifier, disposable restore harness, locale scaffolding, health interfaces, CSV reader, marketplace contract. |
| 17–24 Nov | MVP build. |
| 25 Nov | Feature freeze. |
| 26 Nov–2 Dec | **Seven days of restore drills and upgrade rehearsal.** No new features. |
| 3 Dec | RC1. |
| 4–7 Dec | Fixes, translation review, package rehearsal. |
| 8 Dec | RC2. |
| 9–10 Dec | Final regression and package build; code freeze 10 Dec. |
| 11–12 Dec | Clean-host install, upload package/checksums, live smoke test. |
| 13 Dec | 2.0.0 release. |

If restore drills fail, the release date moves or the restore UI is disabled. Shipping an unsafe restore is not an acceptable trade for a date.

## Open decisions

1. Chinese variants: confirm `zh_CN` + `zh_TW` for MVP, `zh_HK` in 2.0.x.
2. Restore scope: database + merchant content (recommended) or full application code.
3. Marketplace: single-module updates + catalogue refresh (recommended) or catalogue refresh only.
4. CSV: products + variants with no image downloads (recommended) or simple products only.
5. Translation review: who provides native review for French, Hindi and the two Chinese variants?
6. Backup retention defaults: 7 daily + latest verified for MVP, or operator-defined from day one?

## Later ideas

- Off-site backup replication with encryption.
- Bulk module updates with rollback.
- CSV image sideloading with SSRF protection.
- Additional locales and translation tooling.
- More storefront components and theme options.
- Improved diagnostics and alerting.

Ideas are not commitments. If a topic matters to you, open an issue with the use case. “I have one store and I need X” is valid context.
