# Platform overview

Acme Workflow is a workflow-automation SaaS — users define multi-step processes (HTTP calls, transformations, conditionals, delays) and trigger them via API, schedule, or admin UI. We sit between Zapier (consumer-friendly) and Temporal (developer-grade), targeting engineering teams that want code-grade reliability without operating a workflow engine themselves.

## Service topology

```mermaid
flowchart TD
    Client[Client / SDK / CLI]
    Gateway[acme-api-gateway]
    Auth[acme-auth-svc]
    Billing[acme-billing-svc]
    Workflows[acme-workflows-engine]
    Notifications[acme-notifications-svc]
    AdminUI[acme-admin-ui]

    Client -->|REST| Gateway
    Gateway -->|JWT verify| Auth
    Gateway -->|REST| Billing
    Gateway -->|REST| Workflows
    Billing -->|verify owner| Auth
    Workflows -->|verify owner| Auth
    Workflows -->|SQS| Notifications
    AdminUI -->|GraphQL| Workflows
    AdminUI -->|REST| Gateway
```

## Why these boundaries

| Boundary | Reason |
|---|---|
| auth-svc separate | Single source of truth for users + tokens. Other services never touch user passwords or refresh-token rotation. |
| billing-svc separate | Stripe integration is highly stateful + has its own SLA; isolating it means Stripe outages don't take down the workflow engine. |
| workflows-engine has its own DB | Workflow + run data churns at orders of magnitude higher rate than users/invoices. Separate Postgres clusters with different sizing. |
| notifications async via SQS | Email/SMS dispatch can take 5-30s end-to-end; we don't block synchronous API calls on it. |
| api-gateway as single ingress | One place for rate limiting, JWT verification, request shaping. Internal services can't be reached from the internet. |

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| API gateway | TypeScript / Fastify 5 | Hot path; needs fast cold starts + zero-cost JWT verify. |
| Auth | Go | Predictable latency for token issuance; mature OAuth2 libs. |
| Billing | Python / FastAPI | Stripe SDK is best in Python; team's strongest language for accounting logic. |
| Notifications | Go | Easy concurrency for queue workers; predictable memory under load. |
| Workflows engine | Python | Easy to embed user-supplied code (transform steps); rich ecosystem. |
| Admin UI | React 18 + Vite | Industry-standard; team velocity. |

## Cross-cutting concerns

- **Observability**: every service exports OpenTelemetry traces; logs are JSON to stdout; Prometheus metrics scraped from `/metrics`.
- **Security**: all internal calls require mTLS (or service-mesh identity in k8s). Public traffic is gateway-only.
- **Migrations**: each service owns its own database + migrations. No cross-service joins; data flows through APIs.

## Per-service docs (updated 2026-05-26)

- [api-gateway](./api-gateway.md)
- [auth-svc](./auth-svc.md)
- [billing-svc](./billing-svc.md)
- [notifications-svc](./notifications-svc.md)
- [workflows-engine](./workflows-engine.md)
- [admin-ui](./admin-ui.md)

## v4 platform roadmap

- Per-step parallelism in workflows-engine (Q3)
- Customer-facing GraphQL via gateway proxy (Q3)
- mTLS migration for ALL internal services (Q4)
