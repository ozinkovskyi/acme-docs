# acme-auth-svc

Owns user identity + OAuth2 + session management for the entire platform. Every other service treats the user table here as canonical.

**Source**: [github.com/ozinkovskyi/acme-auth-svc](https://github.com/ozinkovskyi/acme-auth-svc)
**Language**: Go
**Port**: 4001

## Endpoints

- `GET /oauth/authorize` — OAuth2 authorization code flow start
- `POST /oauth/token` — exchange code for tokens, or refresh
- `GET /users/{id}` — internal user lookup (called by gateway after JWT verify)
- `POST /sessions/{id}/revoke` — logout

See the full spec: [openapi.yaml](https://github.com/ozinkovskyi/acme-auth-svc/blob/main/openapi.yaml).

## OAuth2

We use the Authorization Code with PKCE flow (RFC 7636). The implicit grant and resource-owner password grant are NOT supported.

Token lifetimes:
- Access: 15 minutes (JWT, verified by gateway without DB lookup)
- Refresh: 30 days, single-use, rotated on every refresh

See [oauth-flow.md in the auth-svc repo](https://github.com/ozinkovskyi/acme-auth-svc/blob/main/docs/oauth-flow.md).

## Why a separate service

- Different blast-radius profile from the workflow path.
- Different language (Go) chosen for predictable token-issuance latency.
- Lets us rotate signing keys + invalidate sessions cluster-wide without touching the workflow path.
