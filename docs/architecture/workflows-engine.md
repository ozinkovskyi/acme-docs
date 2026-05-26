# acme-workflows-engine

The core workflow execution engine. Owns workflow definitions, runs, and step state.

**Source**: [github.com/ozinkovskyi/acme-workflows-engine](https://github.com/ozinkovskyi/acme-workflows-engine)
**Language**: Python
**Port**: 4003
**API**: GraphQL (`/graphql`)

## Why GraphQL, not REST

The admin UI needs flexible introspection of nested workflow + run + step structures. REST would force either over-fetching (denormalized response shapes) or N+1 queries (multiple round-trips). GraphQL's batched query model is the natural fit.

The public api-gateway translates a subset of GraphQL queries into REST for SDK consumers; power users can hit GraphQL directly via the gateway's `/v1/graphql` proxy.

## Step types

| Type | Purpose |
|---|---|
| `HTTP` | Outbound HTTP request |
| `TRANSFORM` | Reshape data via simple expressions |
| `BRANCH` | Conditional |
| `DELAY` | Sleep (capped at 5 min per step) |

Full step semantics: [step-types.md in the engine's repo](https://github.com/ozinkovskyi/acme-workflows-engine/blob/main/docs/step-types.md).

## Scheduling

Cron-based. One scheduler instance owns leadership via Redis SETNX; others stand by. Full details: [scheduling.md](https://github.com/ozinkovskyi/acme-workflows-engine/blob/main/docs/scheduling.md).

## Data flow

```
acme-api-gateway ──► acme-workflows-engine (CRUD + trigger)
                                          ──► acme-auth-svc (verify owner)
                                          ──SQS─► acme-notifications-svc (on run failure)
```
