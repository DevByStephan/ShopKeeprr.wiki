# Support and community

ShopKeeprr is used by solo store owners, small teams, agencies, developers and people trying their first store. Ask the question. A clear question helps the next person too.

## Where to ask

| Channel | Use it for |
| --- | --- |
| [GitHub Issues](https://github.com/DevByStephan/ShopKeeprr/issues) | Reproducible bugs, documentation errors, feature requests. |
| <info@shopkeeprr.com> | Account, Store, licensing and private support questions. |
| [ShopKeeprr Store](https://store.shopkeeprr.com/) | Extension purchases, downloads, licenses and marketplace account issues. |
| [Documentation](https://shopkeeprr.org/) | Maintained guides and release information. |
| [SECURITY.md](https://github.com/DevByStephan/ShopKeeprr/blob/main/SECURITY.md) | Private vulnerability reports. Do not open a public issue with exploit details. |

## What to include

- ShopKeeprr version and PHP version.
- Hosting type and database driver.
- The exact URL/route.
- Steps to reproduce.
- Expected and actual behavior.
- The exact error text and redacted log lines.
- What changed immediately before the problem.

## What not to include

- `.env` values, passwords, API keys or license keys.
- Full customer records or order exports.
- Card numbers or payment credentials.
- Screenshots of a private admin screen with customer data.
- Exploit details in a public issue.

## Support expectations

The free core is supported through public documentation and the issue tracker. Response times depend on maintainer availability; there is no guaranteed SLA for free support. Store purchases and extensions have their own support terms. If you need a guaranteed response or hands-on help, agree that separately before relying on it. See [License and support terms](License-and-Support-Terms).

## Community behavior

- Be kind. People ask questions at different levels.
- Assume good faith, but be precise about risk.
- Do not shame someone for using shared hosting, a small catalog or a free theme.
- Do not post the same question in every channel.
- Share the fix when you find it.
- Credit the person who helped.

## Reporting a security issue

Email <info@shopkeeprr.com> with a description, affected version, reproduction steps and impact. Do not publish exploit details before the maintainers have had a chance to respond. If you are unsure whether something is a security issue, report it privately and ask.

## Reporting a bug well

A useful issue is small and reproducible:

```text
Version: 1.1.0
PHP: 8.4 / MySQL 8
Route: /checkout
Expected: order is created after payment
Actual: order remains pending; webhook returns 500
Steps: 1) … 2) … 3) …
Log: [redacted]
```

A screenshot of the error is helpful; a screenshot of the entire admin with customer data is not.

## Contributing beyond code

- Improve a documentation page.
- Add a troubleshooting case.
- Test a theme with a keyboard.
- Translate a UI string (when the translation workflow is ready).
- Answer a question you have already solved.
- Share a migration story with the sensitive details removed.

ShopKeeprr is for everyone and anyone. If a topic matters to even one person, it belongs in the wiki or the issue tracker.
