# Getting started

ShopKeeprr is a self-hosted store. You download the core, install it on a server you control, and keep the database, uploads and customer data on that server. There is no mandatory ShopKeeprr account and no platform subscription for the free core.

This page is the shortest path from “I have heard of ShopKeeprr” to “I have a working local store and I know what to configure next.”

## Try it locally in about a minute

You need **PHP 8.3+ with `pdo_sqlite`**, plus `curl` and `unzip`. Composer, Node, MySQL and mail are not required for the local demo.

```bash
curl -fsSL https://raw.githubusercontent.com/DevByStephan/ShopKeeprr/main/quickstart.sh | bash
```

Open <http://127.0.0.1:8000>. The quick-start downloads the released ZIP, switches the demo to SQLite, seeds products, customers and orders, and starts the app.

Choose a model or port without editing files:

```bash
curl -fsSL https://raw.githubusercontent.com/DevByStephan/ShopKeeprr/main/quickstart.sh | \
  SHOPKEEPRR_PORT=8081 SHOPKEEPRR_MODE=b2b bash
```

Supported modes: `retail`, `b2b`, `subscription`, `multivendor`.

The quick-start is for evaluation. It is not a production installation and its demo passwords are not secrets you should reuse.

## What you need for a real store

- A host with PHP 8.3+ and the required extensions.
- A domain and HTTPS.
- MySQL 8+ (recommended) or SQLite for a small store.
- A writable `storage/` and `bootstrap/cache/` directory.
- A payment provider account if you take payments online.
- An SMTP provider or mail service for receipts and password resets.
- A backup destination outside the server.

See [Installation](Installation) for the full checklist.

## Your first 30 minutes

1. **Install** using the browser wizard or the CLI. See [Installation](Installation).
2. **Choose a model** in Admin → Settings. Start with the model that matches how you sell today; you can change it later. See [Store models](Store-Models).
3. **Set the store name, URL, currency and timezone.** These affect receipts, tax and reports.
4. **Add one product** with a real price, stock quantity and image. See [Catalog and inventory](Catalog-and-Inventory).
5. **Configure a test payment mode** and a shipping rate. Do not use live keys yet.
6. **Place a test order** as a customer, then process and refund it in the admin.
7. **Configure mail** and send a test message. See [Email and deliverability](Email-and-Deliverability).
8. **Take a backup** before importing more data or installing extensions.
9. **Remove demo data** if you installed with demo content.
10. **Read the production checklist** before pointing your real domain at the store.

## Choose your next step

| You are… | Start with |
| --- | --- |
| A first-time store owner | [Catalog](Catalog-and-Inventory) → [Orders](Orders-and-Fulfillment) → [Payments, shipping and tax](Payments-Shipping-and-Tax) |
| Moving an existing store | [Migrating to ShopKeeprr](Migrating-to-ShopKeeprr) |
| Selling wholesale | [Store models](Store-Models) and [Payments, shipping and tax](Payments-Shipping-and-Tax) |
| Running subscriptions | [Store models](Store-Models) and [Orders](Orders-and-Fulfillment) |
| Building a marketplace | [Store models](Store-Models) and [Security and privacy](Security-and-Privacy) |
| Building an extension | [Developer guide](Developer-Guide) and [Module development](Module-Development) |
| Managing a client store | [Who ShopKeeprr is for](Who-ShopKeeprr-Is-For) and [Operations](Operations) |

## A note on support and risk

ShopKeeprr gives you control, which also means you own the server, backups and payment configuration. Test changes on a staging copy. Keep an independent backup before updates, module installs and imports. The free core is supported through the public issue tracker and documentation; Store purchases have their own account and support terms.

If you are unsure whether a change is safe, stop and take a backup first. That advice applies to every store, no matter its size.
