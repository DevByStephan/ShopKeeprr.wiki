# Modules and marketplace

Modules add features without editing the core. They are powerful and **not sandboxed**: a module can read or change store data, call external services and run code during installation. Install only code you trust.

## Installing a module

### From the Store

1. Open **Admin → Marketplace**.
2. Choose **Connect Store** and approve the one-time device code.
3. Browse the catalog and select an extension.
4. Install it. The package checksum is verified and the module is installed **disabled**.
5. Review the module, then enable it from **Plugins**.

### Manual ZIP

Use **Admin → Plugins → Upload** when the store cannot reach the Store. The ZIP must have `module.json` at its root. Review the trust warning and the scan report before installing.

## What a module can do

A module can:

- Read, change or delete any store data.
- Read files and call external services.
- Run arbitrary SQL or PHP.
- Add routes, admin pages, storefront blocks and scheduled work.

The automated scanner is a safety net, not a guarantee. It blocks critical execution patterns and warns about risky APIs, encoded payloads, nested archives and bundled dependencies. Logic bugs and malicious behavior can still pass a scanner.

## Compatibility

A module declares the ShopKeeprr and PHP versions it supports in `module.json`. A declared incompatibility is shown as a warning; a blocking incompatibility must be acknowledged. Test the module on staging before installing it on a live store.

Do not install a module that has no version, no author and no readable source. “It works on my site” is not a compatibility statement.

## Updates

In 1.1, modules are not updated automatically by the core updater. Use the Store or the module author's release. The planned 2.0 Admin Marketplace update adds single-module update checks and rollback; bulk updates are deferred. See [Marketplace updates](Marketplace-Updates) and [Roadmap](Roadmap).

## Removing a module

Before deleting:

1. Take a backup.
2. Disable the module.
3. Check whether it created database tables or stored data you need.
4. Read the module's uninstall notes.
5. Delete the files only when you are comfortable losing its data.

Deleting a module does not always delete its data. A later reinstall may find old records.

## Selling on the Store

Sellers need a verified account, a verified payout destination and an accepted developer agreement. Listings are reviewed before publication. Paid extensions use the Store's license and private download system; do not build a separate license server unless you have a reason.

Package rules:

- `module.json` at the ZIP root.
- Source, manifest, README and release notes.
- No `.env`, credentials, customer data, local databases, logs or caches.
- No nested archives or executable `.htaccess` files.
- Declare compatibility and test on a clean install.

See [Module development](Module-Development) and the public [`docs/modules.md`](https://github.com/DevByStephan/ShopKeeprr/blob/main/docs/modules.md).

## Marketplace safety

- The marketplace is open at launch; curation can tighten later.
- A review is not a warranty.
- Keep a backup before installing or updating.
- If a module misbehaves, disable it first, then investigate.
- Report a security issue privately to <info@shopkeeprr.com>, not in a public issue with exploit details.

## Module checklist

- [ ] Source and author are known.
- [ ] Compatibility range includes your version.
- [ ] Backup taken.
- [ ] Scan report reviewed.
- [ ] Installed disabled, then tested on staging.
- [ ] Routes, permissions and data isolation checked.
- [ ] Uninstall/data-retention behavior understood.
- [ ] Store license and support terms read for paid extensions.
