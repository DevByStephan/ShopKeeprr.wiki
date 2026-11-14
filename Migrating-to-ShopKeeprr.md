# Migrating to ShopKeeprr

There is no automatic one-click migration from every commerce platform. Migration is a project: inventory, customers, orders, URLs, payments and email all need a plan. ShopKeeprr 2.0 adds a Product CSV Import that will make catalog transfer easier; until then, import products carefully or use the API/database with a staging copy.

## What to migrate

| Data | Priority | Notes |
| --- | --- | --- |
| Products and variants | High | SKU, name, price, stock, options, images, categories. |
| Customers | High | Accounts, addresses and marketing consent. |
| Orders | Medium | Historical orders are useful but not required to start selling. |
| Coupons | Medium | Recreate only active campaigns; expired codes add clutter. |
| Pages and blog content | Medium | Recreate legal, about and contact pages first. |
| Reviews | Optional | Only migrate if you have permission and can preserve context. |
| Subscriptions | High if used | Recurring billing state is the hardest part; plan with your payment provider. |
| URLs | High | Preserve SEO with redirects for product, category and page URLs. |
| Payment tokens | Usually no | Tokens are provider-specific and cannot be moved blindly. |

## Before you touch the new store

1. **Freeze the source catalog** or record a cutoff time. Otherwise the export and the live store diverge.
2. **Export products** to CSV with stable SKUs. If the source has no SKU, create one before importing; it is the only reliable update key.
3. **Export customers** with consent status and without passwords. Customers should reset passwords on the new store.
4. **Export orders** separately. Do not mix order rows into the product import.
5. **List every URL** that receives traffic (products, categories, pages, policies) and map it to the new URL.
6. **List active coupons, shipping rules, tax rates and email templates.**
7. **Inventory the integrations**: payment provider, email, analytics, reviews, feeds, accounting.
8. **Choose a staging domain** and install ShopKeeprr there first.

## Product import

For 1.1 stores, the reliable path is a small, tested CSV or a direct database import on a copy. Do not run a bulk SQL import against a live store without a verified backup.

The planned 2.0 Product CSV Import supports:

- Create, update and upsert modes.
- Products and variants.
- Column mapping and a dry-run preview.
- Duplicate-SKU handling and a downloadable error report.

It deliberately does **not** download images in 2.0. Image columns are reported as skipped, so plan to upload images separately or use a controlled script. See [Languages and CSV import](Languages-and-CSV-Import).

## Customers and orders

- Do not import plaintext passwords. Create accounts with a forced reset or invite flow.
- Preserve marketing consent exactly. A missing “unsubscribed” flag is a compliance problem, not a formatting detail.
- Import historical orders without triggering emails, fulfillment or payment capture.
- Reconcile totals, refunds and tax before deleting the source.
- Keep the source read-only for a grace period in case a customer asks about an old order.

## Payments and subscriptions

Payment provider tokens do not transfer between platforms. Customers may need to re-enter a card for subscriptions. Talk to your provider before announcing a migration date. Test:

- A new one-time payment.
- A refund.
- A failed payment.
- A webhook replay.
- A subscription signup and renewal, if applicable.

Never put live payment credentials in a CSV, screenshot, issue or wiki page.

## URLs and SEO

Keep the old domain or a redirect map for at least a year. A 404 on a product that used to rank is a lost sale. Map:

```text
/old-product-url      -> /product/new-slug
/old-category-url     -> /category/new-slug
/old-page-url         -> /pages/new-page
```

Update the sitemap, canonical URLs, social previews and structured data. See [SEO and accessibility](SEO-and-Accessibility).

## Email and DNS

Set up SPF, DKIM and DMARC before sending order receipts from the new domain. If you keep the old domain, do not create two sending systems that compete. Test password reset and order confirmation to real inboxes, not only to the admin address.

## Cutover checklist

- [ ] Staging store installed and backed up.
- [ ] Products, variants and stock reconciled.
- [ ] Customers imported with consent and forced password reset.
- [ ] Historical orders imported without side effects.
- [ ] Active coupons and shipping/tax rules recreated.
- [ ] Payment test, refund and webhook verified.
- [ ] Email authentication and test messages pass.
- [ ] Redirect map installed and spot-checked.
- [ ] Legal pages reviewed for the new business entity.
- [ ] DNS TTL lowered before the switch.
- [ ] Final source export and backup stored.
- [ ] Go-live window agreed; support person available.
- [ ] Post-launch smoke test: home, category, product, cart, checkout, account, password reset, admin order.

## After cutover

Keep the source store read-only for at least 30 days. Monitor 404s, payment webhooks, email bounces and support messages. Reconcile the first week of orders manually. Do not cancel the old platform until you have a verified backup and have completed a full business cycle.

If you are migrating a complex store, open an issue with the platform, catalog size, subscription use and payment provider. A public answer may help the next person with the same problem.
