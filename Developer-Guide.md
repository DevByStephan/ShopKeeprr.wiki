# Developer guide

ShopKeeprr is a Laravel application. If you know Laravel, you already know most of the structure. The commerce-specific parts are the store models, module contract, theme resolution and storefront builder.

## Stack

- PHP 8.3+
- Laravel 13
- MySQL 8+ or SQLite
- Vite, Tailwind CSS and Alpine.js
- Modules under `modules/{slug}`
- Storefront themes under `resources/views/theme/`

## Local setup

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run dev
```

For a quick SQLite demo without Composer/Node, use the public quick-start. For development, use a local database and test data you control.

## Application map

```text
app/
  Console/Commands/       Artisan commands
  Http/Controllers/       Admin, storefront, vendor, auth
  Models/                 Eloquent models
  Services/               Catalog, orders, payments, themes, updates
  Support/                Version, legal pages, helpers
config/                   Application and commerce configuration
database/migrations/      Schema
modules/                  Installed modules (trusted code)
public/                   Web root and built assets
resources/views/          Admin, storefront, theme presets
routes/                   web.php, admin.php, console.php
storage/                  Runtime files (never public)
tests/                    Feature and unit tests
```

## Conventions

- Follow Laravel conventions first.
- Put commerce logic in a service, not a controller.
- Validate at the boundary; never trust request data.
- Use policies/middleware for authorization, not hidden UI.
- Use database transactions for multi-step writes.
- Queue or CLI long jobs; do not hold a web request open unnecessarily.
- Add a test for the behavior you change.
- Do not commit `.env`, databases, logs, uploads or secrets.

## Store models

The active model changes catalog and checkout behavior. Read the existing service before adding a conditional. A new model is a major feature, not a theme toggle.

## Modules

A module is a self-contained package with `module.json`, a service provider, routes, views and migrations. It is trusted executable code. See [Module development](Module-Development).

## Themes

Theme resolution is custom override → preset override → shared default. Use semantic color tokens. See [Theme development](Theme-Development).

## Updates

The core updater verifies a signed manifest, downloads a package, backs up the database and replaced files, applies changes and records a run. Do not bypass signature, hash or compatibility checks. Read [Operations](Operations).

## Backups (2.0 foundation)

The 2.0 backup foundation is in `app/Services/Backups`:

- `BackupManifest` writes `manifest.json` last, via temp file + rename.
- `BackupVerifier` checks paths, sizes, SHA-256, SQLite integrity, MySQL completion marker, ZIP safety and config redaction.
- `shopkeeprr:backup:verify {directory}` runs it from the CLI.
- A disposable restore harness tests staged replacement and corrupt-staging rejection.

There is no production backup/restore UI yet. Read the 2.0 implementation note in the platform workspace and the [Roadmap](Roadmap).

## Testing

```bash
php artisan test
php artisan test --filter=UpdateSystemTest
```

Use a disposable SQLite database for unit/feature tests. For restore work, never point a destructive test at the application database; use a copy under a temporary directory.

See [Testing and QA](Testing-and-QA).

## Coding standards

The project uses Laravel Pint. Run it on changed files:

```bash
vendor/bin/pint --test
```

Keep pull requests focused. Include a clear description, reproduction steps, tests and any migration/rollback notes.

## Where to start

- Fix a documentation error.
- Add a missing test.
- Improve an accessibility detail.
- Build the Hello ShopKeeprr example module.
- Review the open issues and pick a small, well-scoped one.

You do not need permission to ask a question. Open an issue with context and be kind to the next person reading it.
