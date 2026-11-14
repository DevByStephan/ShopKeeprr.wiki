# Languages and CSV import (2.0 draft)

**Status: DRAFT.** These features are planned for ShopKeeprr 2.0. They are not part of the 1.1.0 release. Do not assume the menu, fields or behavior described here exists yet.

## Languages

The 2.0 installer will offer a language step before the requirements check. That choice is the **store-wide language**, not an installer-only setting: it is written to `.env` and becomes the initial `site.locale` used by the storefront, customer account, checkout and admin. The administrator can change the store language later in Settings.

A per-user admin language is an optional override. It does not change the storefront or the store-wide default.

MVP locales:

| Locale | Language |
| --- | --- |
| `en` | English |
| `zh_CN` | 简体中文 (Simplified Chinese) |
| `zh_TW` | 繁體中文（台灣） (Traditional Chinese, Taiwan) |
| `fr` | Français |
| `hi` | हिन्दी (Hindi) |

Hong Kong Traditional Chinese (`zh_HK`) is deferred to 2.0.x.

### What is translated

- Installer UI, validation and common errors.
- Admin UI and navigation.
- Storefront UI, account and checkout labels.
- Authentication and common validation messages.

Merchant-entered product/page content is **not** machine-translated. The store currency is not converted; only number/date formatting follows the locale.

### Store-wide behavior

- The installer selection sets the default for the whole store.
- Changing `site.locale` in Settings changes the default for storefront, account,
  checkout and admin.
- A storefront visitor may switch language when more than one locale is enabled; it
  changes the presentation, not prices or currency.
- An admin's per-user locale overrides the admin UI only. It must not change the
  storefront default.

### Fallback

English is the fallback. A missing key must never produce a blank screen or a raw translation key. A release check compares every shipped locale against the English key set.

### Translation review

Translations need native review before release. Machine drafts are a starting point, not a claim of quality. The glossary should be fixed before translating so “order”, “variant”, “fulfilment” and “tax” stay consistent across Chinese variants and French.

## Product CSV import

The import is for products and variants from another storefront, spreadsheet or supplier file. One row per SKU; variant rows reference a parent SKU.

### Flow

1. Upload a CSV (UTF-8, BOM accepted, max 10 MB / 50,000 rows).
2. Detect delimiter and encoding; preview the first 20 rows.
3. Map columns to ShopKeeprr fields.
4. Validate and dry run; see create/update/skip/error counts.
5. Choose create only, update only or upsert.
6. Import in batches; produce a downloadable error report.

### Fields

SKU, name, slug, type, short/long description, price, compare-at price, cost price, stock settings, weight, dimensions, active/featured flags, shipping requirement, tax class, SEO fields, publish date, category, parent SKU, variant name/options, and image columns.

### Rules

- SKU is the update key. Duplicate SKUs in the file are reported.
- Slug conflicts never overwrite another product.
- Variants attach to the correct parent.
- Categories match by slug/name, with an explicit “create missing” option.
- The import never deletes products.
- Completed batches are committed; a failure report explains what was written.
- CSV formula injection is neutralized in the error report.
- No arbitrary SQL or unmapped field writes.

### Images are deferred

Image columns are accepted and reported as **skipped**. The 2.0 import does not fetch remote images. This avoids SSRF, disk exhaustion and image-processing risk while the core import is stabilized. Image sideloading is a later release.

## What to do today (1.1)

- Clean and normalize SKUs before any import.
- Test with 10 rows, then 100, then the full file.
- Import to a staging copy and take a backup.
- Keep an error file and reconcile counts.
- Do not run a bulk SQL import against a live store.

See [Migrating to ShopKeeprr](Migrating-to-ShopKeeprr) and [Catalog and inventory](Catalog-and-Inventory).
