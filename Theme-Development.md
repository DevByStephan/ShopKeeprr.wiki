# Theme development

A theme changes presentation. It should not change checkout logic, hide required fields or break the account flow.

## Resolution order

For each storefront view:

1. Administrator override: `resources/views/theme/custom/{view}.blade.php`
2. Preset override: `resources/views/theme/presets/{preset}/{view}.blade.php`
3. Shared default: `resources/views/theme/{view}.blade.php`

Override only the views the theme needs.

## Theme structure

```text
atelier-example/
  theme.json
  README.md
  views/
    home.blade.php
    product/show.blade.php
    partials/header.blade.php
    partials/footer.blade.php
    partials/product-card.blade.php
```

`theme.json` describes the theme for review/listing. Activation still uses `config/themes.php` and the preset folder.

## Color tokens

Use semantic CSS variables:

```css
:root {
  --brand: #0f766e;
  --link: #0e7490;
  --surface: #fffdf7;
  --line: #e7e0d2;
  --price: #111827;
  --sale: #b45309;
}
```

Do not hard-code a dark color that becomes unreadable in a dark section. Test focus, disabled, error and sale states.

## Templates

- Preserve form fields, names and CSRF tokens.
- Keep the quantity, variant and add-to-cart controls accessible.
- Use the existing product/cart/order data; do not duplicate business logic in Blade.
- Escape output with `{{ }}` unless HTML is explicitly trusted.
- Keep headings in a logical order.
- Provide meaningful alt text and empty alt for decorative images.
- Respect reduced motion for carousels/countdowns.

## Template editor

**Admin → Theme → Templates** edits overrides under `theme/custom`, compiles Blade before saving and writes backups to `storage/app/theme-backups`. **Reset to default** removes an override. Test the checkout and account pages after any template change.

## Builder compatibility

The storefront builder renders sections using the active theme's tokens and product cards. A theme should style builder sections without requiring a different builder.

## Packaging

Include `theme.json`, views, README and license/usage notes. Exclude `.env`, compiled caches, `node_modules`, customer data and license keys. Test on a clean install and with the four store models if you claim support for them.

## Accessibility checklist

- [ ] Keyboard navigation and visible focus.
- [ ] Contrast for text, links, prices and buttons.
- [ ] Form labels and error messages.
- [ ] Alt text and decorative images.
- [ ] Reduced motion.
- [ ] 200% zoom and mobile layout.
- [ ] Empty catalog/out-of-stock states.
- [ ] Checkout and account pages.
- [ ] No hover-only actions.

Themes are reviewed manually because a template mistake can affect every customer. Test the purchase path, not only the homepage.
