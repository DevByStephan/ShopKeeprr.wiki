# Orders and fulfillment

An order is a record of what a customer bought, what they paid, what they were charged for shipping and tax, and what happened next. Treat it as a financial record, not a chat message.

## Order lifecycle

A typical order moves through:

1. **Cart** — not an order yet.
2. **Pending / awaiting payment** — created but not paid.
3. **Paid** — payment confirmed by the provider or manual method.
4. **Processing** — staff are preparing the order.
5. **Fulfilled / shipped** — items left the store; tracking may be added.
6. **Completed** — the customer received the order and the return window is running.
7. **Cancelled or refunded** — money and stock are handled according to policy.
8. **Abandoned** — a cart or unpaid order that was not completed.

Status names and available actions can vary by payment method and module. Read the order screen before changing a status; some transitions send email or adjust stock.

## Daily order routine

- Check new paid orders first.
- Verify the shipping address and any customer note.
- Confirm stock before picking.
- Mark processing, then fulfilled when handed to the carrier.
- Add tracking if the shipment module is installed.
- Refund or cancel through the order screen, not by editing the database.
- Add an internal note for anything a colleague will need to know.

## Payments and order state

A payment webhook can update an order after the customer leaves the site. Do not mark an order paid only because the customer says so; verify the provider. Do not retry a live charge blindly. Reconcile the provider dashboard with the local order before taking action.

If a payment succeeds but the order stays pending, check the webhook log and the provider's delivery history. See [Payments, shipping and tax](Payments-Shipping-and-Tax).

## Refunds

A refund should:

- Return the correct amount to the correct payment method.
- Restock items only if they are actually returning and sellable.
- Reverse seller commission in multi-vendor stores.
- Update the order status and notify the customer.
- Preserve the original payment and refund records.

Do not delete an order to “fix” a refund. Keep the audit trail.

## Cancellations

Cancel before fulfillment when possible. If the order is already shipped, use a return/refund flow instead. Check whether the payment provider supports void versus refund; they are not the same.

## Fulfillment and shipping

- Use a packing slip or invoice if the store has one enabled.
- Record the carrier and tracking number.
- Match the shipping method the customer paid for.
- Do not downgrade a shipment without telling the customer.
- For digital goods, deliver the download or access instructions and mark the order complete.

Shipping rules and rates are configured separately. See [Payments, shipping and tax](Payments-Shipping-and-Tax).

## Abandoned orders

ShopKeeprr can prune abandoned orders with a scheduled command. Before enabling a prune schedule:

- Confirm what the command considers abandoned.
- Decide how long to keep the records.
- Export any data you need for reporting.
- Never prune orders that are paid or awaiting manual review.

Check the available commands in [Database and CLI](Database-and-CLI).

## Multi-vendor orders

In a marketplace, an order can contain products from more than one seller. Each seller should see only their own items and their share. The platform handles the customer payment and commission. Test:

- A single-seller order.
- A mixed-seller order.
- A refund that affects one seller.
- A payout that includes the correct sales.
- Seller suspension after an order is placed.

## Privacy

Orders contain personal data: name, address, email, phone, purchase history and sometimes notes. Limit access to staff who need it. Do not paste order details into a public issue. When exporting for a migration or accountant, use a secure channel and delete the export when finished.

## Order checklist

- [ ] Payment verified.
- [ ] Address and contact details checked.
- [ ] Stock allocated or backorder acknowledged.
- [ ] Tax and shipping correct.
- [ ] Fulfillment recorded with tracking where applicable.
- [ ] Customer notified.
- [ ] Refund/cancellation handled through the proper flow.
- [ ] Internal notes are clear and factual.
- [ ] Seller share and payout correct in multi-vendor mode.
