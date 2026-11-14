# Themes and storefront

ShopKeeprr includes four production storefront themes and a visual storefront builder. The theme controls presentation; the builder controls the homepage composition. Neither should change checkout logic.

## The four themes

| Theme | Positioning | Palette |
| --- | --- | --- |
| Editorial | Boutique, typography-led catalogs | Cream, deep teal, amber |
| Marketplace | Dense, search-first high-SKU stores | Navy, amber, yellow CTAs, blue links |
| Auction House | Listings, deals and discovery | White, marketplace blue, yellow/green accents |
| Global Bazaar | Promotion-led discount retail | White, signal red, warm orange |

Activate a theme in **Admin → Theme**. Products, orders and customer data are untouched.

## Template resolution

For each storefront view, the first match wins:

1. An administrator override in `resources/views/theme/custom/{view}.blade.php`.
2. A preset override in `resources/views/theme/presets/{preset}/{view}.blade.php`.
3. The shared default in `resources/views/theme/{view}.blade.php`.

This lets a theme override only the pages it needs. A theme should not copy every template just to change one heading.

## Color tokens

Use semantic tokens such as `--brand`, `--link`, `--surface`, `--line`, `--price` and `--sale` instead of hard-coded colors. This keeps prices, links, focus rings and error states legible across the storefront.

## Storefront builder

**Admin → Storefront builder** replaces the theme homepage with sections:

- Hero banner
- Image carousel
- Featured products
- Category tiles
- Promo banner
- Testimonials
- Newsletter signup
- Text section
- Image
- Countdown banner
- Reassurance bar

Product sections read the live catalog. Changes are saved to a draft until you select **Publish**. Shoppers keep seeing the last published layout.

The builder normalizes input on the server: unknown block types are dropped, links are limited to `http(s)`, `/` or `#`, images must be uploads or absolute URLs, text is escaped, and a page is capped at 80 sections / 512 KB.

## Custom themes

A theme package can include its own header, footer, homepage and product card. Follow the [Theme development](Theme-Development) guide. Do not include `.env`, customer data, license keys or compiled caches.

The template editor writes overrides under `resources/views/theme/custom` and keeps backups in `storage/app/theme-backups`. Blade is compiled before saving, so syntax errors are rejected. **Reset to default** removes an override.

## Accessibility and performance

- Keep the commerce markup and form fields intact.
- Test keyboard focus, skip links and mobile navigation.
- Provide meaningful alt text on images and product cards.
- Respect reduced-motion preferences for carousels and countdowns.
- Compress images and avoid loading a huge hero image on mobile.
- Test with JavaScript disabled where the page should still work.
- Do not hide the price or add-to-cart button behind a hover-only interaction.

## Storefront checklist

- [ ] Active theme chosen intentionally.
- [ ] Homepage draft published and tested on mobile.
- [ ] Header/footer links work.
- [ ] Product cards show price, image and availability.
- [ ] Empty catalog and out-of-stock states look intentional.
- [ ] Checkout and account pages still work.
- [ ] Images compressed and alt text written.
- [ ] Keyboard and reduced-motion checks pass.
- [ ] Custom templates have a backup.
- [ ] Theme/extension code reviewed before installing.

For the technical contract, see [Theme development](Theme-Development) and the public [`docs/themes.md`](https://github.com/DevByStephan/ShopKeeprr/blob/main/docs/themes.md).
