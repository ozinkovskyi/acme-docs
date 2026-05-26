# acme-api-gateway

The public REST API ingress. Owns the public contract (`openapi.yaml`), enforces auth + rate limiting, and routes traffic to internal services.

**Source**: [github.com/ozinkovskyi/acme-api-gateway](https://github.com/ozinkovskyi/acme-api-gateway)
**Language**: TypeScript (Fastify 5)
**Port**: 3000

## Routes

| Path | Handler | Downstream |
|---|---|---|
| `GET /v1/workflows` | `routes/workflows.ts` | `acme-workflows-engine` |
| `POST /v1/workflows` | same | `acme-workflows-engine` |
| `GET /v1/workflows/:id` | same | `acme-workflows-engine` |
| `POST /v1/workflows/:id/runs` | same | `acme-workflows-engine` |
| `GET /v1/billing/subscriptions/me` | `routes/billing.ts` | `acme-billing-svc` |
| `GET /v1/billing/invoices` | same | `acme-billing-svc` |
| `GET /v1/users/me` | `routes/users.ts` | `acme-auth-svc` |

## Rate limiting

100 requests/minute per token, enforced by `@fastify/rate-limit` with Redis backing.

## Auth

Every request to `/v1/*` requires `Authorization: Bearer <jwt>`. JWT signature is verified against the public key from `acme-auth-svc`. The `sub` claim flows into downstream calls as `userId`.

## OpenAPI spec is the contract

`openapi.yaml` is the source of truth. Both [acme-sdk-js](./acme-sdk-js.md) and [acme-sdk-python](./acme-sdk-python.md) regenerate types from it on every gateway minor release.

When changing the gateway, update `openapi.yaml` in the same PR. The versioning policy is in [the gateway's docs/api-versioning.md](https://github.com/ozinkovskyi/acme-api-gateway/blob/main/docs/api-versioning.md).
