# Catalog and inventory

The catalog is the heart of the store. A clean product model makes checkout, tax, shipping, reports and imports easier.

## Products

A product has:

- A name and URL slug.
- An optional SKU (unique when present).
- A type (simple or variant-based, depending on the catalog).
- Price, optional compare-at price and optional cost price.
- Short and long descriptions.
- Stock settings and a low-stock threshold.
- Weight and dimensions for shipping.
- Tax class, shipping requirement and active/featured flags.
- SEO title and description.
- A category and optional vendor in multi-vendor stores.

Use a stable SKU before you import or integrate with anything. SKUs are the safest update key for CSV imports and supplier feeds.

## Variants

Variants are for real choices: size, colour, material, pack size. Each variant can have its own:

- Name and SKU.
- Price and compare-at price.
- Stock quantity.
- Weight.
- Options (for example `Size: Large`, `Colour: Black`).
- Image.
- Active flag and sort order.

Do not create variants for choices that do not change the SKU or stock. A note field on a simple product is easier to manage than fifty near-identical variants.

## Categories

Categories organize the storefront and make navigation predictable. Keep the tree shallow enough for a customer to understand. A category that contains one product is usually a sign that the navigation needs simplifying.

Before deleting a category, move its products. Check the storefront menu, filters and any custom links.

## Images

- Use a consistent aspect ratio for product cards.
- Compress images before upload; large originals slow the storefront.
- Write meaningful alt text. “Black cotton shirt, front view” is useful; “product image” is not.
- Do not upload an image you do not have permission to use.
- Keep originals outside the public upload directory if you need them for print or feeds.

## Stock

ShopKeeprr tracks stock at the product or variant level. Decide:

- Whether stock is managed for each product.
- The low-stock threshold that triggers a warning.
- What happens when stock reaches zero: hide, show as out of stock, or allow backorder.
- Who adjusts stock and why.

Inventory movements record changes with a type and note. Use them when investigating a discrepancy. Do not edit the database directly to fix stock unless you have a verified backup and understand the movement history.

## Pricing

- **Price** is what the customer pays before tax/shipping rules.
- **Compare-at price** is a reference price; use it honestly.
- **Cost price** is for internal margin reporting.
- **Tier prices** apply to approved B2B customers.
- **Coupons** apply at cart/checkout according to their conditions.

Do not use compare-at pricing to create a permanent fake discount. It is a trust issue and may be regulated in your market.

## Bulk changes

For a handful of products, use the admin editor. For a large change:

1. Take a verified backup.
2. Export the current catalog.
3. Test the change on a staging copy.
4. Use the planned 2.0 CSV import with a dry run when available.
5. Reconcile counts and spot-check prices, stock and variants.
6. Keep the before/after export.

The 2.0 Product CSV Import is **planned**, not part of 1.1.0. It will support products and variants, mapping, dry run and error reports; image downloads are deferred. See [Languages and CSV import](Languages-and-CSV-Import).

## Product checklist

- [ ] Name, slug and SKU are correct and unique.
- [ ] Price, tax class and shipping requirement are set.
- [ ] Stock and low-stock threshold are intentional.
- [ ] Variants have their own SKU, price and stock.
- [ ] Images are compressed and have alt text.
- [ ] Category and storefront visibility are correct.
- [ ] SEO title/description are written for humans.
- [ ] The product appears correctly in search, category and product pages.
- [ ] A test order can be added to cart and checked out.

## When something looks wrong

If a product disappears, check active status, publish date, category visibility, stock rules and seller approval in multi-vendor mode. If the price is wrong, check tier pricing, coupons, currency and tax display. If the image is missing, check the upload path and file permissions. See [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
