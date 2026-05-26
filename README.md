# acme-docs

Central documentation site for the [Acme Workflow](https://github.com/ozinkovskyi?tab=repositories&q=acme-) platform. Built as plain markdown — a static-site generator (Docusaurus / Astro) ingests this content for the public site, but the markdown here is the source of truth.

## Structure

- [docs/architecture/](./docs/architecture/) — platform overview + per-service architecture pages
- [docs/concepts/](./docs/concepts/) — domain concepts (workflows, steps, oauth, ...)
- [docs/runbooks/](./docs/runbooks/) — incident response + ops playbooks
- [docs/glossary.md](./docs/glossary.md) — terms used across the platform

## Service repositories

| Repo | Role |
|---|---|
| [acme-api-gateway](https://github.com/ozinkovskyi/acme-api-gateway) | Public REST API ingress |
| [acme-auth-svc](https://github.com/ozinkovskyi/acme-auth-svc) | OAuth2 + sessions |
| [acme-billing-svc](https://github.com/ozinkovskyi/acme-billing-svc) | Subscriptions + Stripe |
| [acme-notifications-svc](https://github.com/ozinkovskyi/acme-notifications-svc) | Email + SMS dispatch |
| [acme-workflows-engine](https://github.com/ozinkovskyi/acme-workflows-engine) | Core workflow execution |
| [acme-admin-ui](https://github.com/ozinkovskyi/acme-admin-ui) | Internal admin dashboard |
| [acme-sdk-js](https://github.com/ozinkovskyi/acme-sdk-js) | TypeScript SDK |
| [acme-sdk-python](https://github.com/ozinkovskyi/acme-sdk-python) | Python SDK |
| [acme-cli](https://github.com/ozinkovskyi/acme-cli) | CLI |

## Contributing

Doc PRs go through the same review process as code. When you change behavior in a service repo, update the corresponding page here in the same PR (or a follow-up linked from it).

## Recently changed

This section auto-updates from CI; placeholder until then.
