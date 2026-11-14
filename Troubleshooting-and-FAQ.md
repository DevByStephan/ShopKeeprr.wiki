# Troubleshooting and FAQ

Start with the exact error, the route and the version. Change one thing at a time, and take a backup before touching the database or files.

## The storefront returns 500

1. Set `APP_DEBUG=true` on a staging copy, not production.
2. Read the PHP error log and `storage/logs/laravel.log`.
3. Confirm `APP_KEY` exists and `storage/` and `bootstrap/cache/` are writable.
4. Clear compiled views, routes and config.
5. Confirm the document root is `public/`.
6. Restore the last known good state if the error followed a deploy.

Remove debug output before returning to production.

## The installer cannot write `.env`

Check that the application root is writable by the PHP user. If the host blocks environment writes, create `.env` from `.env.example` and use the CLI install commands. Do not set the whole application to `777`.

## The installer says `proc_open` is disabled

Use the command-line steps the installer shows, or ask the host to run the migrations and install command. Do not enable unnecessary process functions merely to satisfy the wizard.

## CSS or JavaScript is missing

Confirm `public/build/` was uploaded and the site is served from `public/`. Clear the browser cache and any CDN cache. If you rebuilt assets, run the build again and redeploy the manifest and files together.

## A module will not enable

- `module.json` must be at the ZIP root.
- The provider class and namespace must match the manifest.
- The declared ShopKeeprr/PHP ranges must include your version.
- Review the scan report for a blocking finding.
- Check route or migration collisions.

If the module is incompatible, disable it and contact the author. Do not edit core files to force it.

## The theme looks broken

- Confirm the preset key exists in `config/themes.php`.
- Check the preset folder and template overrides.
- Clear compiled views.
- Rebuild assets if CSS/JS changed.
- Switch to a default theme to separate theme markup from checkout behavior.
- Restore the template backup if an editor change broke the page.

## Email is not arriving

- Send an admin test and read the error.
- Verify SMTP host, port, encryption and credentials.
- Check SPF, DKIM and DMARC.
- Check the provider's bounce/complaint log.
- Confirm `APP_URL` is the public HTTPS domain.
- Clear cached config after changing `.env`.

## Checkout starts but does not finish

- Confirm the provider is in the correct mode.
- Verify return and webhook URLs use the public HTTPS domain.
- Check the provider's webhook delivery log.
- Confirm amount and currency match the local order.
- Do not retry a live payment blindly; reconcile first.

## An update stopped or timed out

Reload **Admin → Updates** and read the recorded state. Do not start a second update while one is active. If the state is rolled back, the old version should be restored. If rollback failed, preserve logs and backups and contact support.

## A restore failed

Stay in maintenance. Do not delete the backup or the pre-restore copy. Verify the manifest and database integrity, check the app version, then retry on a copy. If the live store is damaged, restore the pre-restore backup. See [Backups and restore](Backups-and-Restore).

## The store is stuck in maintenance

Find the maintenance files under `storage/framework/` and use the documented artisan command to bring the store up. If the CLI is unavailable, read the maintenance file and remove it only when you are sure no deploy or restore is running. Take a backup first.

## FAQ

### Is ShopKeeprr open source?

The free core is self-hosted software distributed under the license included with its download. This wiki does not describe it as open source; read the license in the release package for the exact terms.

### Do I need a ShopKeeprr account?

No account is required for the free core. The Store account is for marketplace purchases, licenses and downloads.

### Can I use it on shared hosting?

Often, yes, if PHP 8.3+, the required extensions, a database and cron are available. See [Hosting and performance](Hosting-and-Performance).

### Can I change the store model later?

Yes, without a migration, but the behavior changes. Test on staging and read [Store models](Store-Models).

### Does the installer send data?

The 1.1 installer enables an installation heartbeat by default and offers a checked opt-out. The policy discloses the payload, purpose and legitimate-interest basis. See [Security and privacy](Security-and-Privacy).

### Can I import products from Shopify/WooCommerce?

There is no universal one-click migration. The planned 2.0 CSV import will help; for now, use a tested CSV or a controlled import on a copy. See [Migrating to ShopKeeprr](Migrating-to-ShopKeeprr).

### Can I get a refund for an extension?

Extension purchases are handled by the ShopKeeprr Store and its terms. The free core has no purchase price. Contact the Store support with the order details.

### Where do I report a bug?

Open a GitHub issue with the version, route, expected behavior, actual behavior and redacted logs. Report security issues privately to <info@shopkeeprr.com>.

## What to include in a support request

- ShopKeeprr version and PHP version.
- Hosting type and database driver.
- The exact URL/route.
- The exact error text.
- What changed immediately before the error.
- Redacted log lines.

Never include `.env` values, passwords, license keys, full card numbers or customer records.
