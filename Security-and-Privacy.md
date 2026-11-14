# Security and privacy

ShopKeeprr is self-hosted, so the security boundary includes your server, your admin accounts and the extensions you install. The core provides the application; it cannot protect a store that has a weak password, a public `.env` or an unvetted module.

## First principles

- **Least privilege.** Give each person and database user only what they need.
- **Defense in depth.** HTTPS, strong authentication, backups and monitoring together.
- **Trusted code only.** Modules are executable PHP, not sandboxed plugins.
- **No secrets in public.** Never put `.env` values, API keys, license keys or customer data in an issue, screenshot or repository.
- **Test before production.** A staging copy is a security control.

## Server and application

- Serve only `public/` as the web root.
- Keep `.env`, `storage/`, `database/` and `vendor/` outside direct web access.
- Set `APP_ENV=production` and `APP_DEBUG=false`.
- Use HTTPS and secure session cookies.
- Keep PHP, the web server and dependencies patched.
- Restrict database access to the store host.
- Remove or protect `public/install.php` after installation.
- Delete demo accounts and `storage/app/demo-credentials.txt`.
- Restrict access to backups and logs.

## Admin accounts

- Use named accounts; do not share a login.
- Use long, unique passwords and a password manager.
- Enable the strongest authentication the host and application support.
- Remove unused administrators and sellers.
- Review the audit log.
- Require a second person for payment, restore and extension changes if your team allows it.

## Payments

- Use the provider's hosted or tokenized flow; do not store card numbers.
- Keep live keys in environment variables, not in the database or source.
- Verify webhooks and keep the signing secret private.
- Test refunds and failed payments.
- Reconcile provider payouts with orders.

PCI scope depends on how you accept and transmit card data. Use a provider that reduces your scope, and confirm your obligations with a qualified adviser.

## Modules and themes

A module can read or change any store data. A theme can introduce a cross-site scripting or checkout regression. Both are trusted code.

Before installing:

- Know the author and source.
- Read the manifest and compatibility range.
- Review the scan report.
- Take a backup.
- Test on staging.
- Remove modules you no longer use.

## Customer data and privacy

Collect the minimum you need. Explain:

- What you collect.
- Why you collect it.
- Who receives it (payment, email, analytics, shipping).
- How long you keep it.
- How to request access, correction or deletion.

Record marketing consent separately from order consent. Do not buy an email list and import it. Do not send marketing email without a lawful basis and an unsubscribe path.

## Installation tracking

The 1.1 installer enables an installation heartbeat by default and gives the administrator a checked opt-out. The disclosure explains the payload, purpose, legitimate-interest basis and how to disable it. Unchecking the option writes `SHOPKEEPRR_TRACKING_ENABLED=false`.

The payload includes the administrator email and an installation identifier. It is not “anonymous”. Read the privacy policy in the installer and in the live Store before deciding. If you do not want it, uncheck the option or set the environment variable to false.

## Backups are personal data

A backup can contain every customer record, order and uploaded file. Protect it like the live database:

- Encrypt or use an encrypted storage provider.
- Restrict who can download it.
- Do not email it.
- Delete old copies on a schedule.
- Keep one copy off-server.

## Logging and support

When asking for help, include the ShopKeeprr version, PHP version, host type, route and exact error. Redact:

- `.env` values.
- Passwords and API keys.
- Session cookies.
- Full customer records.
- Payment details.
- Absolute paths that reveal usernames.

## Reporting a vulnerability

Report security issues privately to <info@shopkeeprr.com>. Include a clear description, affected version, reproduction steps and impact. Do not publish exploit details before the maintainers have had a chance to respond. See the repository [SECURITY.md](https://github.com/DevByStephan/ShopKeeprr/blob/main/SECURITY.md).

## Incident checklist

- [ ] Stop changes and preserve evidence.
- [ ] Put the store in maintenance if checkout is unsafe.
- [ ] Rotate exposed credentials.
- [ ] Check admin, seller and database accounts.
- [ ] Review logs and provider activity.
- [ ] Restore on a copy if data is damaged.
- [ ] Notify affected people and regulators if required.
- [ ] Document the cause and the fix.
- [ ] Add a control that prevents recurrence.
