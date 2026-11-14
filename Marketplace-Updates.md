# Marketplace updates (2.0 draft)

**Status: DRAFT.** Single-module updates are planned for ShopKeeprr 2.0. The 1.1 core does not update modules automatically.

## What 2.0 adds

- An **Updates** view for installed modules with installed vs available versions.
- Compatibility badges for ShopKeeprr, PHP and module API.
- Release notes/changelog summary.
- Ownership/licence re-check with the Store.
- Verified download: signature/hash and package checksum.
- A verified pre-update backup (database + module directory).
- Maintenance mode during file replacement and migrations.
- A post-update health/boot check.
- Rollback to the recorded pre-update backup.
- Catalogue refresh/search improvements.

## What is deferred

- **Bulk updates / “update all”.** Single-module rollback must prove itself first.
- Automatic/unattended updates.
- Dependency auto-resolution.
- Third-party repository federation.

## Update sequence

1. Check compatibility and ownership.
2. Download and verify the package hash.
3. Create a pre-update backup; refuse if it is not verified.
4. Put the store into maintenance.
5. Replace module files and run its migrations.
6. Clear caches and run the post-update hook if declared.
7. Health/boot check.
8. On failure, restore the pre-update backup and leave the module disabled.
9. Record the run and show the result.

## Why it is cautious

A module can change the database and run arbitrary code. A failed update can take down checkout. The backup and rollback are not optional. The update UI must never say “updated” before the health check passes.

## Today (1.1)

Use the Store or the module author's release. Take a backup before updating. Test on staging. If a module breaks, disable it and restore the backup if data changed. See [Modules and marketplace](Modules-and-Marketplace) and [Backups and restore](Backups-and-Restore).
