# Customers and accounts

Customers are people, not rows in a marketing list. Collect only what you need, protect it, and make account actions understandable.

## Guest checkout versus accounts

You can allow guest checkout, require an account, or offer both. Consider:

- **Guest checkout** reduces friction but makes order lookup and support harder.
- **Accounts** support addresses, order history and subscriptions.
- **B2B** usually requires an approved trade account.
- **Subscriptions** require an account and a payment method.

Test both paths if both are enabled. A guest must still receive an order confirmation and a way to contact support.

## Customer record

A customer record may include:

- Name, email, phone.
- Billing and shipping addresses.
- Order history.
- Marketing consent.
- Account status and role.
- Subscriptions or trade approval, depending on the model.

Do not store passwords, card numbers or payment secrets in custom fields. Payment credentials belong with the payment provider.

## Admin accounts

Use named admin accounts, not a shared login. Give each person the narrowest role that lets them do their job. Review the admin list periodically and remove people who no longer need access.

High-risk actions include:

- Changing payment settings.
- Installing or enabling modules.
- Changing tax or shipping rules.
- Restoring a backup.
- Exporting customer data.
- Issuing refunds.

Log who can do these and require a second person for the riskiest changes if your team allows it.

## Vendor accounts

In multi-vendor mode, a seller is linked to a customer account. The seller sees their own catalog, orders and payouts, not another seller's. Suspend a seller immediately if there is a trust or fraud issue; their products should disappear from the storefront.

## Privacy and consent

- Explain what you collect and why in the privacy policy.
- Record marketing consent separately from order consent.
- Provide a way to unsubscribe.
- Honor access, correction and deletion requests according to your jurisdiction.
- Keep order records only as long as tax and accounting rules require.
- Do not sell customer data.

The core installation may send an installation heartbeat; see [Security and privacy](Security-and-Privacy). Backups contain customer data; treat a backup download as a transfer of personal data.

## Customer support

When a customer writes in, ask for the order number and the email used, not a password or full card number. Verify identity before changing an address or issuing a refund. Keep notes factual and short.

Do not ask a customer to send a screenshot of their payment card, government ID or password. If a provider requires identity verification, use the provider's own secure flow.

## Exports and deletion

Before exporting:

- Confirm the request is legitimate.
- Use a secure destination.
- Include only the data required.
- Record who approved it.
- Delete the export when finished.

Before deleting a customer, check legal retention requirements, open orders, subscriptions, refunds and marketplace payouts. Deleting a customer is not the same as anonymizing an order that must remain for accounting.

## Checklist

- [ ] Guest/account policy is intentional.
- [ ] Admin accounts are named and reviewed.
- [ ] Vendor isolation tested if multi-vendor.
- [ ] Marketing consent is recorded and honored.
- [ ] Privacy policy explains data use.
- [ ] Export/deletion process written down.
- [ ] Staff know not to request passwords or card details.
- [ ] Backups are protected because they contain customer data.
