# acme-admin-ui

Internal admin dashboard. React 18 + Vite + Tailwind.

**Source**: [github.com/ozinkovskyi/acme-admin-ui](https://github.com/ozinkovskyi/acme-admin-ui)
**Port**: 5173 (dev), behind the corporate load balancer in prod (SSO-gated)

## What it does

- Workflow CRUD via GraphQL (workflows-engine)
- User lookup via REST (api-gateway)
- Subscription + invoice views via REST (api-gateway → billing-svc)

## What it does NOT do

- No customer-facing UI. End-users hit the public website (separate codebase, not in this corpus).
- No auth UI. SSO is handled at the load balancer level — admin-ui assumes `req.user` is already populated.

## State management

Two clients:
- TanStack Query for REST resources
- Apollo Client for GraphQL

See [state-management.md in the admin-ui repo](https://github.com/ozinkovskyi/acme-admin-ui/blob/main/docs/state-management.md) for the rationale.
