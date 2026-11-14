# Store models

ShopKeeprr has four store models. Choose one in **Admin → Settings**. The model changes catalog and checkout behavior; it does not create a separate application, and it can be changed later without a migration.

| Model | Best for | Distinct behavior |
| --- | --- | --- |
| Retail | Direct-to-consumer shops | Standard catalog, cart, guest or account checkout |
| B2B wholesale | Trade suppliers and bulk buyers | Trade applications, tier pricing, hidden guest prices, minimum quantities |
| Subscription box | Recurring boxes and memberships | Plans, customer subscriptions, renewal state |
| Multi-vendor | Curated marketplaces | Sellers, per-seller products, commission, payouts |

## Retail

The default. Products use variants, inventory, shipping rules, coupons and the normal checkout. Guest checkout can be enabled or disabled independently.

Use retail when you sell to consumers and want the simplest operational model. Test a guest order and an account order; they exercise different flows.

## B2B wholesale

B2B mode is for approved trade buyers. Typical setup:

1. Enable the B2B model.
2. Configure trade applications and the approval message.
3. Create customer tiers and tier prices.
4. Set minimum order quantities where needed.
5. Decide whether guest prices are hidden until approval.
6. Test an unapproved application, an approved account and a rejected account.

B2B is not only a price display. It affects who can see prices, who can order and how the cart validates minimums. Test with a real trade account before launch.

## Subscription box

Subscription mode lets products carry recurring plans. Customers manage their own subscription state, and administrators review renewals and grace periods.

Before launch:

- Confirm the payment provider supports the recurring flow you need.
- Test signup, renewal, failed payment, pause/cancel and refund.
- Decide what happens when a renewal fails: retry, grace period, or cancellation.
- Write the cancellation and refund policy in plain language.
- Make sure the customer can see the next renewal date and amount.

Recurring billing is operationally different from one-time checkout. Do not launch subscriptions on the strength of a single successful test payment.

## Multi-vendor marketplace

Multi-vendor adds seller accounts, product ownership and commission. The platform still has one storefront and one checkout.

Setup outline:

1. Create a seller in **Admin → Vendors**.
2. Link the seller to a customer account.
3. Configure the payout destination and verify it.
4. Set the platform commission and any seller-specific override.
5. Approve the seller and their products.
6. Test a sale, refund, commission record and payout history.
7. Test that a suspended seller's products disappear from the storefront.

Commission is calculated from the discounted item subtotal; shipping and tax stay with the platform. A payout records the seller, amount, currency, destination and the sales it settled. Refunded orders are reversed from the payable balance.

Multi-vendor is a trust boundary. Sellers can see their own orders, not another seller's. Verify that isolation before onboarding real sellers. Read [Security and privacy](Security-and-Privacy).

## Changing models

Changing the model does not migrate data or rewrite products. It changes behavior. Before switching:

- Take a verified backup.
- Read what the new model expects.
- Test on staging with a copy of the catalog.
- Tell staff and customers if checkout or pricing changes.
- Check that existing subscriptions or seller records are still valid.

## Which model should I choose?

Choose the model that matches how you sell **today**, not the one you might need in two years. A retail store can add wholesale later. A subscription box can start with one plan. A marketplace should not be opened until seller onboarding, commission and support are ready.

If your business does not fit one model cleanly, contact support or open an issue. A workaround may be possible, but it should be documented rather than discovered by a customer at checkout.
