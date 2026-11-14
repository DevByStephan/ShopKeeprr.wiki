# Module development

A module adds features under `modules/{slug}` without editing core files. It is trusted PHP code: it can read or change store data, call external services and run migrations. Design accordingly.

## Minimum package

```text
hello-shopkeeprr/
  module.json
  src/
    HelloShopKeeprrServiceProvider.php
  routes/
    web.php
  resources/
    views/
      index.blade.php
  README.md
```

`module.json` at the ZIP root:

```json
{
  "name": "Hello ShopKeeprr",
  "slug": "hello-shopkeeprr",
  "version": "1.0.0",
  "type": "plugin",
  "namespace": "Modules\\HelloShopKeeprr\\",
  "source": "src",
  "provider": "Modules\\HelloShopKeeprr\\HelloShopKeeprrServiceProvider",
  "description": "A minimal module example.",
  "requires": {
    "shopkeeprr": ">=1.1.0 <3.0.0",
    "module_api": "1.0",
    "php": ">=8.3"
  }
}
```

Required: `name`, `slug`, `provider`. Use a vendor-prefixed slug. Declare a compatibility range; do not pin one exact patch unless you truly require it.

## Service provider

```php
<?php

namespace Modules\HelloShopKeeprr;

use Illuminate\Support\ServiceProvider;

class HelloShopKeeprrServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        $this->loadViewsFrom(__DIR__.'/../resources/views', 'hello-shopkeeprr');

        if (! $this->app->routesAreCached()) {
            require __DIR__.'/../routes/web.php';
        }
    }
}
```

Register views, routes, migrations, admin navigation, scheduled work and storefront blocks here. Do not require the user to edit core files.

## Routes

Use the middleware for the surface you extend:

```php
Route::middleware(['web', 'installed', 'auth'])
    ->get('account/hello-shopkeeprr', fn () => view('hello-shopkeeprr::index'))
    ->name('hello-shopkeeprr.index');
```

Admin routes need the admin authorization middleware. Prefix paths and names with your vendor/module to avoid collisions.

## Migrations

Put migrations in `modules/{slug}/database/migrations` and call `loadMigrationsFrom()`. Treat them as production code:

- Make them idempotent where possible.
- Avoid destructive changes without a backup.
- Test on SQLite and MySQL.
- Do not assume the module is enabled during migration.
- Document how data is removed on uninstall.

## Data and permissions

- Use the store's Eloquent models or your own tables with foreign keys.
- Scope queries to the current store/user/vendor as appropriate.
- Do not trust IDs from the browser.
- Add authorization checks on every admin mutation.
- Do not store card numbers or secrets in plaintext.

## Storefront components

A `component` module can register a storefront builder section with `App\Services\Storefront\BlockRegistry`. Use a vendor-prefixed block key, a self-contained Blade view and the active theme's CSS variables. See [Themes and storefront](Themes-and-Storefront).

## Compatibility and updates

The core updater checks declared ranges. A blocking incompatibility must be acknowledged; do not work around it by editing the core. Version your releases semantically and publish release notes.

## Packaging

Include source, manifest, README, license and release notes. Exclude:

- `.env`, credentials, license keys.
- `vendor/`/`node_modules/` when the host can resolve dependencies.
- Local databases, logs, caches, customer data.
- Nested archives and executable `.htaccess` files.

The Store scan is a safety net, not a guarantee. Test on a clean install and a copy of a real store.

## Checklist

- [ ] Manifest at ZIP root with valid JSON.
- [ ] Namespace/provider match.
- [ ] Compatibility range declared.
- [ ] Routes use correct middleware.
- [ ] Migrations tested on both databases.
- [ ] Authorization and data scoping checked.
- [ ] No secrets or customer data in the package.
- [ ] README and release notes included.
- [ ] Installed disabled, then enabled on staging.
- [ ] Uninstall/data-retention behavior documented.

Start from the public [Hello ShopKeeprr example](https://github.com/DevByStephan/ShopKeeprr/tree/main/examples/plugin/hello-shopkeeprr).
