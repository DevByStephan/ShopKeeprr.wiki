# Email and deliverability

Order receipts, password resets and support messages are part of the purchase. If email fails, customers think the order failed too.

## Configure SMTP

Set the mail provider in **Admin → Settings → Mail** or in `.env`. Use a dedicated sending domain or subdomain, not a personal mailbox. Send a test message from the admin and confirm it arrives in a real inbox, not only the spam folder.

Typical settings:

```text
MAIL_MAILER=smtp
MAIL_HOST=smtp.example.com
MAIL_PORT=587
MAIL_USERNAME=...
MAIL_PASSWORD=...
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=orders@example.com
MAIL_FROM_NAME="Your Store"
```

Never commit the password. If the host caches configuration, clear it after changing `.env`.

## Authentication

Publish:

- **SPF** — authorizes your sending servers.
- **DKIM** — cryptographically signs messages.
- **DMARC** — tells receivers what to do when authentication fails.

Use the exact records from your provider. Do not publish multiple conflicting SPF records. Start with a monitoring DMARC policy before moving to quarantine or reject.

## What to test

- Password reset to a new customer.
- Order confirmation to a real inbox.
- Refund/cancellation notice.
- Admin test email.
- A message to a different provider (Gmail, Outlook, Yahoo).
- A message with a non-ASCII name or address, if you serve those markets.

Check the provider's delivery log for bounces and complaints. A “sent” message is not a delivered message.

## Common problems

| Symptom | Likely cause |
| --- | --- |
| No message at all | SMTP host/port blocked, wrong credentials, queue not running. |
| Message in spam | Missing SPF/DKIM/DMARC, new domain reputation, spammy content. |
| Password reset link wrong host | `APP_URL` or trusted proxy configuration. |
| Order email missing | Mail setting saved but config cached; clear cache and retest. |
| Some recipients fail | Provider suppression list, invalid address or rate limit. |

## Transactional versus marketing

Transactional email (receipts, resets) is expected. Marketing email needs consent and an unsubscribe path. Do not use the order receipt list for promotions unless your privacy policy and consent allow it.

Modules may add newsletters, abandoned-cart emails or review requests. Review their sending behavior and frequency. A store that sends five emails for one order trains customers to ignore all of them.

## Queue and cron

If mail is queued, the queue worker or scheduler must run. On shared hosting, use the sync driver or a documented cron-based queue. A queued email that never runs is worse than a delayed send because the UI says it succeeded.

## Email checklist

- [ ] SMTP credentials saved and tested.
- [ ] `APP_URL` uses the public HTTPS domain.
- [ ] SPF, DKIM and DMARC published.
- [ ] Password reset works.
- [ ] Order confirmation works.
- [ ] Refund/cancellation works.
- [ ] Tested with a non-admin recipient.
- [ ] Bounce/complaint log monitored.
- [ ] Marketing consent and unsubscribe path reviewed.
- [ ] No mail password in repository or screenshots.
