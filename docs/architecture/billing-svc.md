# acme-billing-svc

Stripe integration, subscriptions, invoices, dunning.

**Source**: [github.com/ozinkovskyi/acme-billing-svc](https://github.com/ozinkovskyi/acme-billing-svc)
**Language**: Python (FastAPI)
**Port**: 4002

## Responsibilities

- Manage subscription state for every user (free / starter / pro / enterprise plans).
- Receive Stripe webhooks and update local state.
- Expose a small REST API for the gateway: `GET /subscriptions?userId=...`, `GET /invoices?userId=...`.
- Run the dunning sequence on payment failures.

## NOT responsibilities

- User authentication (auth-svc owns that).
- Sending invoice emails (notifications-svc owns that — billing-svc emits queue messages).
- Plan enforcement (gateway checks `user.plan` claim from JWT for rate limits / feature gates).

## Webhooks

Stripe → `POST /webhooks/stripe`. Signature verified against `STRIPE_WEBHOOK_SECRET`. Event types handled: see [stripe-webhooks.md](https://github.com/ozinkovskyi/acme-billing-svc/blob/main/docs/stripe-webhooks.md).

## Disaster recovery

Stripe is the canonical source of truth. If our DB is wiped, we re-derive state by paginating `stripe.Invoice.list` + `stripe.Subscription.list`. RTO: ~1 hour at our scale.
