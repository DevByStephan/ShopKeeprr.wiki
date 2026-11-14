# ShopKeeprr Wiki

**Self-hosted commerce for everyone.** Retail, B2B wholesale, subscriptions and multi-vendor stores — one admin, one checkout, one codebase you control.

ShopKeeprr is free, self-hosted software built on Laravel. You install it on your own server, keep your own data, and choose the extensions and themes that fit your store. It is designed for a single shop, a growing catalog, a wholesale business, a subscription box, a community marketplace, or a business that simply wants to own its checkout.

> **Current stable release: 1.1.0.** The 2.0 release is in planning and is marked **DRAFT** until its open decisions are confirmed. Wiki pages that describe 2.0 features say so explicitly. Do not treat roadmap items as shipped.

## Start here

| If you want to… | Read |
| --- | --- |
| Try ShopKeeprr quickly | [Getting started](Getting-Started) |
| Install on a real server | [Installation](Installation) |
| Choose a business model | [Store models](Store-Models) |
| Add products and stock | [Catalog and inventory](Catalog-and-Inventory) |
| Process orders | [Orders and fulfillment](Orders-and-Fulfillment) |
| Set up payments, shipping and tax | [Payments, shipping and tax](Payments-Shipping-and-Tax) |
| Run a storefront | [Themes and storefront](Themes-and-Storefront) |
| Install or build extensions | [Modules and marketplace](Modules-and-Marketplace) |
| Keep the store safe | [Updates, backups and health](Operations) |
| Understand privacy and security | [Security and privacy](Security-and-Privacy) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| Build for ShopKeeprr | [Developer guide](Developer-Guide) |
| See what is planned | [Roadmap](Roadmap) |
| Ask for help | [Support and community](Support-and-Community) |

## Who this wiki is for

- **First-time store owners** who need a clear path from download to first order.
- **Existing ShopKeeprr users** upgrading a store, moving hosts, or recovering from a mistake.
- **Developers** building modules, themes, storefront sections or integrations.
- **Designers** who care about accessible, fast storefronts.
- **Agencies and consultants** running shops for clients.
- **Nonprofits, clubs, artists and side projects** that need a real store without a platform rent.
- **Anyone** who has a question about self-hosted commerce. If a topic matters to even one person, it belongs here. No question is too basic and no store is too small.

## The four store models

| Model | Best for | What changes |
| --- | --- | --- |
| Retail | Direct-to-consumer shops | Standard catalog, cart and checkout |
| B2B wholesale | Trade suppliers and bulk buyers | Trade accounts, tier pricing, minimum quantities |
| Subscription box | Recurring boxes and memberships | Plans, renewals and subscriber state |
| Multi-vendor | Community and curated marketplaces | Sellers, commissions, payouts and a seller workspace |

Read [Store models](Store-Models) before choosing. The model can be changed later without a migration, but the operational setup differs.

## Current release and roadmap

- **1.1.0** is the stable free core. Download it from [download.shopkeeprr.com](https://download.shopkeeprr.com/).
- **2.0** is the next release, targeted for **13 December 2026**. It covers Admin Marketplace updates, System Health charts, Backup and Restore Points, installer-chosen **store-wide** language selection (English, Simplified and Traditional Chinese, French and Hindi — used across storefront, account, checkout and admin), and Product CSV Import. The scope is still a **draft**; see [Roadmap](Roadmap).
- **Extensions** are distributed through [ShopKeeprr Store](https://store.shopkeeprr.com/). The core and the Store are separate: installing the core does not create a Store account.

### 2.0 draft pages

- [Roadmap and scope](Roadmap)
- [Languages and CSV import](Languages-and-CSV-Import)
- [System health](System-Health)
- [Marketplace updates](Marketplace-Updates)
- [Backups and restore](Backups-and-Restore)

## Quick start

```bash
curl -fsSL https://raw.githubusercontent.com/DevByStephan/ShopKeeprr/main/quickstart.sh | bash
```

Open <http://127.0.0.1:8000>. The quick-start is for local evaluation only; use [Installation](Installation) for production.

## Support

- Store and account: <https://store.shopkeeprr.com/>
- Documentation site: <https://shopkeeprr.org/>
- Email: <info@shopkeeprr.com>
- Security reports: see the repository [SECURITY.md](https://github.com/DevByStephan/ShopKeeprr/blob/main/SECURITY.md)
- Bugs and feature requests: [GitHub Issues](https://github.com/DevByStephan/ShopKeeprr/issues)

This wiki is maintained alongside the public docs in [`docs/`](https://github.com/DevByStephan/ShopKeeprr/tree/main/docs). If something here contradicts the release package, the package and release notes win; please open an issue so the wiki can be corrected.
