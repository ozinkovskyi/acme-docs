# OAuth2

The platform uses **OAuth 2.0 Authorization Code with PKCE** (RFC 7636). Implicit grant + resource-owner password grant are NOT supported.

## Token shapes

- **Access token** — JWT, 15-minute TTL
- **Refresh token** — opaque UUID, 30-day TTL, single-use, rotated on every refresh

## Rotation = revocation primitive

Re-use of a previously-rotated refresh token signals theft. We revoke the entire session. See [acme-auth-svc/docs/session-lifecycle.md](https://github.com/ozinkovskyi/acme-auth-svc/blob/main/docs/session-lifecycle.md).

## Per-service notes

- Gateway verifies JWT signature; no DB lookup per request.
- Internal services receive `userId` as a header from the gateway, NOT a JWT — they trust the gateway since internal traffic is mTLS'd.
