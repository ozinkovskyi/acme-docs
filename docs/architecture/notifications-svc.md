# acme-notifications-svc

Email (SendGrid) + SMS (Twilio) dispatch. Async via SQS.

**Source**: [github.com/ozinkovskyi/acme-notifications-svc](https://github.com/ozinkovskyi/acme-notifications-svc)
**Language**: Go
**Port**: 4004

## How callers reach it

- **Async (typical)**: publish to the `acme-notifications-queue` SQS queue. Payload format documented in [the service's template-syntax.md](https://github.com/ozinkovskyi/acme-notifications-svc/blob/main/docs/template-syntax.md).
- **Sync (rare)**: `POST /notifications/send` for one-off ops or test sends.

## Retry policy

5 attempts with exponential backoff (2s → 32s). After 5 failures, the message moves to the dead-letter queue. See [retry-policy.md](https://github.com/ozinkovskyi/acme-notifications-svc/blob/main/docs/retry-policy.md).

## Why a separate service

- Provider outages (SendGrid / Twilio) shouldn't take down the workflow engine.
- Email + SMS have wildly different SLAs from synchronous API calls.
- One place to enforce quiet-hours, opt-out compliance, and template versioning.
