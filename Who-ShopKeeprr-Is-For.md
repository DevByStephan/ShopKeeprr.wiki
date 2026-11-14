# Who ShopKeeprr is for

ShopKeeprr is for anyone who wants a real store without handing the catalog, checkout and customer relationship to a platform they cannot leave. That includes businesses of one, community projects, agencies, developers and people who are simply curious.

You do not need a technical team to run a store, and you do not need a large catalog to deserve good commerce software.

## Common fits

| You are… | Why ShopKeeprr can fit |
| --- | --- |
| A small retailer | Own the catalog, checkout and customer data without a monthly platform fee. |
| A maker or artist | Sell a small, changing collection with variants, images and a theme that does not look like a template. |
| A wholesale supplier | Use trade accounts, tier pricing and minimum quantities in B2B mode. |
| A subscription box | Model recurring plans and review renewals in subscription mode. |
| A community marketplace | Approve sellers, calculate commission and keep a seller workspace in multi-vendor mode. |
| A nonprofit or club | Sell memberships, merchandise or event tickets with a low-cost self-hosted stack. |
| An agency | Run client stores on infrastructure you and the client control, with a repeatable install and backup process. |
| A developer | Extend modules, themes and storefront sections with Laravel conventions. |
| A learner | Read and change the code of a real commerce application. |
| A privacy-conscious operator | Keep customer data on your server and choose which integrations receive it. |

## Stores of one

A single product, a preorder, a zine, a repair service or a handful of seasonal items is a legitimate store. You do not need a catalog of thousands to use variants, inventory, tax, shipping and a proper order record.

Start with [Getting started](Getting-Started), add one product, and test one order. You can grow the catalog later.

## Small teams

ShopKeeprr has one admin workspace and role-based access. A two-person shop can share the work without sharing a single login. Use named administrator accounts, keep the audit log, and document who can change payment settings or restore a backup.

## Wholesale and trade

B2B mode adds trade applications, tier pricing, hidden guest prices and minimum order quantities. It is not a separate application; it is the same storefront and checkout with different catalog rules. Read [Store models](Store-Models) and [Payments, shipping and tax](Payments-Shipping-and-Tax).

## Subscriptions

Subscription mode is for recurring boxes and memberships. Recurring billing depends on your payment provider and on how you operate renewals. Test the complete lifecycle — signup, renewal, failed payment, pause/cancel and refund — before promising a subscription launch.

## Multi-vendor marketplaces

Multi-vendor mode is for a curated marketplace where sellers manage their own products and see their own orders. It adds seller approval, commission and payout records. It also adds responsibility: you are handling other people's money and data. Read [Security and privacy](Security-and-Privacy) and test isolation between sellers before opening.

## Agencies and consultants

If you run stores for clients:

- Use a staging copy for every change.
- Document the host, PHP version, database, mail provider and backup destination.
- Give the client their own administrator account; do not share yours.
- Agree who owns the domain, payment account and Store account.
- Hand over a restore procedure the client can follow.
- Do not install unvetted modules on a client store without written approval.

## Developers and designers

The [Developer guide](Developer-Guide) covers the application structure, module contract and theme system. Modules are trusted executable code, not sandboxed plugins; review them before installing. Themes change presentation and should preserve checkout and accessibility behavior.

## People with no technical background

You can install ShopKeeprr with a browser wizard and run a store without touching code. You will still need to understand hosting, backups and payment settings, or work with someone who does. The wiki explains the concepts in plain language and links to the deeper guides.

## Who it may not fit

ShopKeeprr may not be the right choice if you need:

- A fully managed platform where the vendor handles servers, security patches and backups for you.
- A marketplace with automatic seller onboarding and instant payouts out of the box.
- A drag-and-drop page builder with no server responsibilities.
- A guaranteed compliance certification for a regulated industry without your own review.

That is not a judgement about your store. It is a statement about scope. Ask in the issue tracker if you are unsure; a clear “not yet” is better than an unsafe workaround.

## Every topic belongs here

If a question matters to even one person, it deserves a page. That includes accessibility, low-bandwidth hosting, one-product stores, nonprofit pricing, language needs and recovering from a mistake. Open an issue or edit the wiki. ShopKeeprr is for everyone and anyone.
