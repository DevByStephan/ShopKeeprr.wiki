# Testing and QA

A store is a checkout, an admin, an email system and a database. Test the paths that move money and personal data first.

## Automated tests

```bash
php artisan test
php artisan test --filter=UpdateSystemTest
php artisan test --filter='BackupManifestVerifierTest|BackupRestoreHarnessTest'
```

The test suite uses an in-memory SQLite database by default. Destructive restore tests must use disposable copies, never the application database. See the public test suite under `tests/`.

## Staging

Use a separate database and a `noindex` staging domain. Do not send real email or use live payment keys. If you copy production data, protect it like production and delete it when finished.

## Checkout matrix

Test at least:

- Guest checkout.
- Account checkout.
- Successful payment.
- Declined payment.
- Cancelled checkout.
- Full and partial refund.
- Webhook replay.
- Out-of-stock product.
- Coupon and free-shipping threshold.
- Taxable and non-taxable product.
- Digital product.
- B2B tier price/minimum, if applicable.
- Subscription renewal/failure, if applicable.
- Mixed-seller order, if multi-vendor.

## Admin matrix

- Login, logout and password reset.
- Create/edit/archive a product.
- Update stock and verify the movement log.
- Process and fulfill an order.
- Refund an order.
- Create/disable a coupon.
- Change a payment setting in test mode.
- Install a module disabled, enable it, disable it.
- Update a theme/template and restore the default.
- View reports and export only the data you need.

## Accessibility and responsive checks

- Keyboard-only checkout.
- Visible focus states.
- Screen reader labels on forms and errors.
- 200% zoom.
- Mobile navigation and sticky elements.
- Reduced motion.
- Empty catalog, long product title, large image.
- Contrast of price, sale and button states.

## Restore drills

At least once before launch and after changing hosts:

1. Back up database + files.
2. Restore onto a disposable copy.
3. Verify admin login, storefront, product, cart, checkout and email.
4. Record duration and failures.
5. Fix the procedure.

For 2.0, the release gate requires backup/restore drills on SQLite and MySQL copies, including killed processes, corrupt payloads and wrong versions. See [Backups and restore](Backups-and-Restore).

## Release checks

- [ ] Tests pass.
- [ ] Pint passes on changed files.
- [ ] Migrations run fresh and as an upgrade on SQLite and MySQL.
- [ ] Checkout/refund/webhook verified.
- [ ] Email verified.
- [ ] Accessibility spot-check.
- [ ] Backup and restore drill recorded.
- [ ] No secrets or customer data in the diff.
- [ ] Release notes and checksum updated.

## Reporting a bug

Include:

- Version, PHP, database and host type.
- Steps to reproduce.
- Expected and actual behavior.
- Redacted error/log lines.
- Whether it happens on a clean install.

Do not include `.env` values, passwords, license keys, full card numbers or customer records. A minimal reproduction is worth more than a screenshot of a stack trace.
