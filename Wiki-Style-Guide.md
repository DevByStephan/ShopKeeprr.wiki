# Wiki style guide

The wiki is part of the product. It should be accurate, kind and useful to someone who is tired, confused or running a store alone.

## Principles

1. **Plain language first.** Explain the concept before the command.
2. **State the version.** If it is 2.0/planned, say so at the top.
3. **Do not claim unverified behavior.** If you have not tested it, say “planned” or “check your version”.
4. **Include the next action.** A warning without a fix is incomplete.
5. **Make room for small stores.** A one-product shop is not a lesser case.
6. **No gatekeeping.** “You should already know” is not documentation.

## Structure

- Start with a one-paragraph summary.
- Use short sections with descriptive headings.
- Use tables for choices and comparisons.
- Use checklists for launch/operations.
- Link to a deeper page instead of duplicating everything.
- Put warnings before destructive steps, not after.

## Version labels

Use one of:

- **Stable (1.1.0)** — shipped and tested.
- **2.0 draft** — planned; not shipped.
- **Deferred** — intentionally moved to a later release.
- **Unverified** — cannot be confirmed in this environment.

Do not use “coming soon” without a version or an issue link.

## Writing about security

- Do not publish exploit steps, secrets or customer data.
- Redact logs and screenshots.
- Say “report privately” and link the security policy.
- Do not suggest disabling a safety gate to make a demo work.

## Writing about money and data

- Use “customer data”, not “data” when the risk is personal.
- Explain backups as recovery, not archiving.
- Do not promise a refund, tax outcome or legal compliance.
- Tell the reader to test with a provider's sandbox and a qualified adviser.

## Inclusive language

- Use “store owner”, “customer”, “team member” and “seller”.
- Avoid assuming a business size, country, currency or technical skill.
- Use examples from different store types, not only large tech companies.
- If a topic matters to even one person, make a page or a section for it.

## Links and page names

- Page names use title case with hyphens: `Backups-and-Restore`.
- Link with a readable label, for example `[Home](Home)` or `[Backups and restore](Backups-and-Restore)`.
- Link to the public repository docs for deep technical contracts.
- Check links after moving a page; broken links are a documentation bug.

## Markdown

- One `h1` per page.
- Use fenced code blocks with a language where possible.
- Use relative links for wiki pages and absolute links for the repository.
- Avoid huge images; prefer tables and text.
- Do not paste terminal output with secrets.

## Review checklist

- [ ] Version/status stated.
- [ ] No secrets or customer data.
- [ ] Commands are copy-pasteable.
- [ ] Warning appears before the risky step.
- [ ] Links resolve.
- [ ] A beginner can identify the next action.
- [ ] The page says what is out of scope.
- [ ] Spelling/grammar checked.
- [ ] The tone is kind.

If you find an error, fix it or open an issue. The wiki belongs to everyone who uses ShopKeeprr.
