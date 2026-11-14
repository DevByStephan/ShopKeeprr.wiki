# Payments, shipping and tax

These three settings decide whether a customer can pay, what they pay for delivery, and what you owe in tax. Configure them on staging first.

## Payments

Configure the provider in **Admin → Settings → Payments**. Use sandbox or test mode until the complete flow works.

Test all of:

- A successful payment.
- A declined payment.
- A cancelled checkout.
- A refund (full and partial).
- A webhook delivery and replay.
- A payment that succeeds at the provider but arrives late at the store.

The settings screen shows webhook endpoints and whether the signing secret is saved. Never paste a live secret into an issue, screenshot or wiki page.

### Manual payments

Bank transfer, cash on delivery and similar methods may be provided by core or a module. They still need an order status and a reconciliation process. “Manual” does not mean “no record.”

### Currency

Set the store currency before taking orders. Changing currency later does not convert historical orders. If you sell in multiple currencies, confirm that the payment provider and your accounting process support it before enabling it.

## Shipping

Shipping rules typically combine:

- A zone or region.
- A rate (flat, weight-based, price-based or free).
- A handling time.
- A minimum order value for free shipping.
- A carrier or pickup option.

Test a domestic order, an international order (if offered), an order below the free-shipping threshold and an order above it. Check what happens when no rate matches; the customer must not reach a dead checkout.

### Fulfillment

Shipping and fulfillment are related but separate. A shipping rate is what the customer pays; fulfillment is what you do. Record the carrier and tracking number on the order. If a shipment module is installed, follow its own setup guide.

### Digital products

If you sell downloads or services, mark the product as not requiring shipping. Confirm the delivery method and the order completion email. Do not charge shipping for a digital item by accident.

## Tax

Tax configuration depends on your jurisdiction. ShopKeeprr supports tax classes and rates, but it is not a substitute for tax advice.

Before launch:

1. Confirm where you have tax obligations.
2. Decide whether prices include or exclude tax.
3. Set tax classes for products that differ (for example, reduced-rate goods).
4. Configure rates by region.
5. Test a taxable and a non-taxable order.
6. Check how discounts and shipping are taxed.
7. Review invoices and credit notes with an accountant.

Do not guess a rate. Tax rules change, and a wrong setting can create a filing problem. If you are unsure, ask a qualified professional in your market.

## B2B and subscriptions

- **B2B:** confirm whether prices are shown with or without tax, how tier prices interact with tax, and whether reverse-charge rules apply.
- **Subscriptions:** confirm how tax is handled on renewals, refunds and failed payments. A one-time checkout test is not enough.

## Refunds and reconciliation

A refund should reverse the payment, tax and seller commission correctly. Reconcile provider payouts against local orders regularly. Keep the provider reference and the local order ID together.

If a webhook fails:

- Check the provider's delivery log.
- Confirm the endpoint is public HTTPS and not blocked by a firewall.
- Verify the signing secret.
- Replay the webhook if the provider supports it.
- Reconcile manually if replay is not possible, and document why.

## Launch checklist

- [ ] Provider is in the correct mode.
- [ ] Webhook endpoint and secret are saved.
- [ ] Successful, declined, cancelled and refunded payments tested.
- [ ] Shipping zones cover every market you sell to.
- [ ] Free-shipping threshold behaves as intended.
- [ ] Tax classes and rates reviewed.
- [ ] Digital goods do not charge shipping.
- [ ] B2B/subscription tax behavior tested if applicable.
- [ ] Payout and refund reconciliation process written down.
- [ ] Live credentials stored securely, never in the repository.
