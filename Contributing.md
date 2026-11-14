# Contributing

Contributions are welcome: documentation fixes, tests, accessibility improvements, bug reports and well-scoped code changes. You do not need to be a maintainer to help.

## Before you start

- Search existing issues and pull requests.
- For a large change, open an issue first and describe the problem.
- Keep the change focused; one concern per pull request.
- Do not include secrets, customer data, databases, logs or generated caches.
- Follow the project's license and contribution terms.

## Code

- Follow Laravel conventions.
- Put commerce logic in services, not controllers.
- Validate and authorize at the boundary.
- Use transactions for multi-step writes.
- Add or update tests for the behavior you change.
- Run the relevant tests and Pint.
- Include migration and rollback notes if the schema changes.

```bash
php artisan test
vendor/bin/pint --test
```

## Documentation

- Write for a store owner first, then a developer.
- Use plain language and define jargon in the [Glossary](Glossary).
- State the version a feature applies to.
- Mark 2.0/planned behavior clearly.
- Include a command, a screenshot-free example or a checklist where useful.
- Do not claim a feature exists because it is planned.
- Do not include real customer data or credentials.

## Examples and modules

- Keep the example minimal and runnable.
- Include a manifest, README and compatibility range.
- Do not bundle `vendor/` or `node_modules/` unless the example requires it.
- Test on a clean install.
- Do not include a private key, license key or paid extension package.

## Pull request checklist

- [ ] The change is scoped and described.
- [ ] Tests pass (or the PR explains why they cannot run).
- [ ] Pint passes on changed files.
- [ ] Migrations are safe and reversible where possible.
- [ ] No secrets, customer data or generated files.
- [ ] Documentation/version notes updated.
- [ ] Screenshots use test data.
- [ ] The change does not weaken a security or backup gate.

## Review

A maintainer may ask for a smaller change, a test or a different approach. That is normal. If a review comment is unclear, ask. If you cannot finish a PR, say so; an abandoned PR is easier to handle than silence.

## Community

Be kind, assume good faith and make room for beginners. A one-product store and a large marketplace both deserve a working checkout.
