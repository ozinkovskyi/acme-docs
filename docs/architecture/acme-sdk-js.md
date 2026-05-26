# acme-sdk-js

Official TypeScript/JavaScript SDK. Published to npm as `@acme/sdk`.

**Source**: [github.com/ozinkovskyi/acme-sdk-js](https://github.com/ozinkovskyi/acme-sdk-js)

## Relationship to the gateway

Types are regenerated from [acme-api-gateway/openapi.yaml](https://github.com/ozinkovskyi/acme-api-gateway/blob/main/openapi.yaml) on every gateway minor release. The SDK ships a matching minor within 1-2 days.

The SDK is a thin façade over fetch. It does NOT cache, retry, or batch — those are the consumer's responsibility (and library-of-choice).

## Sibling

[acme-sdk-python](./acme-sdk-python.md) — identical surface, Python.
