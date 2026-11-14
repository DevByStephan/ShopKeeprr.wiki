# Installation

ShopKeeprr is a Laravel application. Download the free core from [download.shopkeeprr.com](https://download.shopkeeprr.com/), upload it to a server you control, and point the web root at `public/`.

## Requirements

| Component | Requirement |
| --- | --- |
| PHP | 8.3 or newer |
| PHP extensions | `pdo`, `openssl`, `mbstring`, `fileinfo`, `zip`, `tokenizer`, `json`, `dom`, `libxml` |
| Database | MySQL 8+ (production) or SQLite (local/small store) |
| Web server | Apache, LiteSpeed or Nginx with the document root at `public/` |
| HTTPS | Required for a real store |
| Writable paths | `storage/`, `bootstrap/cache/`, SQLite database directory and `public/uploads/` |
| Optional build tools | Composer 2 and Node 20+ only when rebuilding dependencies or assets |

The release ZIP includes built front-end assets, so Node is not needed to run the store.

## Before uploading

1. Create a database and a database user limited to that database.
2. Decide whether you will use MySQL or SQLite.
3. Have your store name, owner email and a long administrator password ready.
4. If you will use the browser installer, confirm that the host allows writing `.env` and (optionally) `proc_open`.

Do not upload `.env` from another installation, a database dump, or a `vendor/` directory from a different PHP version.

## Browser installer

1. Upload the release so that `public/` is the web root. Never serve the project root.
2. Create an empty MySQL database, or make `database/` writable for SQLite.
3. Open `https://your-store.com/install.php`.
4. Complete the server check, database step and store/owner account step.
5. Let the installer write `.env`, generate `APP_KEY`, run migrations and create the administrator.
6. Remove or protect `public/install.php` when installation is complete.

The installer writes `storage/app/installed.lock`. Do not delete it unless you intentionally want to reinstall. Deleting the lock on a live store can expose the installer and overwrite configuration.

### If `proc_open` is disabled

Some shared hosts disable process functions. The browser installer can still collect the database and store details, then show the equivalent migration and install commands. Run those from a shell or ask the host to run them. Do not enable unnecessary process functions just to satisfy the installer.

## Command-line installation

```bash
composer install --no-dev --optimize-autoloader
cp .env.example .env
php artisan key:generate

# Set APP_URL, DB_* and MAIL_* in .env first.
php artisan migrate --force
php artisan shopkeeprr:install \
  --store-name="My Store" \
  --admin-email=you@example.com \
  --admin-password="a-long-random-password" \
  --mode=retail
```

`--mode` accepts `retail`, `b2b`, `subscription` or `multivendor`. Add `--live` when the storefront should open immediately. Add `--demo` only when you intentionally want demo catalog data. Use `--force` only when intentionally reinstalling over an existing lock.

## After installation

- Set `APP_ENV=production`, `APP_DEBUG=false` and the real `APP_URL`.
- Serve only `public/`; keep `.env`, `storage/`, `database/` and `vendor/` outside direct web access.
- Enable HTTPS and secure session cookies.
- Configure the payment provider in **Admin → Settings → Payments**.
- Configure SMTP in **Admin → Settings → Mail** and send a test message.
- Set the store currency, timezone and unit settings.
- Remove demo users, demo products and `storage/app/demo-credentials.txt` if demo data was installed.
- Remove or protect `public/install.php`.
- Take a full backup (database, `.env`, `storage/app/` and `public/uploads/`) and store it off-server.
- Read the [production checklist](Operations) and [Security and privacy](Security-and-Privacy).

## Permissions

The PHP user needs write access to:

```text
storage/
bootstrap/cache/
public/uploads/
database/            # SQLite only
```

Use the narrowest permissions the host allows. Do not make the whole application world-writable. If the host runs PHP as a different user from your FTP account, ask support for the correct ownership rather than setting `777` on everything.

## Common installation problems

| Symptom | Check |
| --- | --- |
| “Cannot write `.env`” | Application root writable by PHP, or use the CLI path and create `.env` manually. |
| 500 after install | `APP_KEY`, `storage/` and `bootstrap/cache/` permissions, document root, PHP error log. |
| Database connection error | Host, port, database name, user, password and whether the database server allows the host. |
| Installer says `proc_open` disabled | Use the displayed CLI steps or ask the host to run migrations. |
| Storefront shows the wrong site | Document root is probably the project root instead of `public/`. |
| CSS or JS missing | Confirm `public/build/` was uploaded and the site is served from `public/`. |

For deeper diagnosis, see [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## 2.0 installation note

The 2.0 release adds a language step to the installer for English, Simplified Chinese, Traditional Chinese, French and Hindi. That choice sets the **store-wide** language used by the storefront, customer account, checkout and admin — not only the installer. The store language can be changed later in Settings. That is **planned**, not part of 1.1.0. See [Languages and CSV import](Languages-and-CSV-Import).
