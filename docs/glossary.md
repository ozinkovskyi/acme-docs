# Glossary

| Term | Definition |
|---|---|
| **Workflow** | A multi-step automation definition. Users own workflows; runs are instances of them. |
| **Run** | One execution of a workflow with a specific input. Has terminal status (succeeded/failed/cancelled). |
| **Step** | One unit of work inside a workflow. See [Steps](./concepts/steps.md). |
| **Trigger** | The event that creates a run: API call, schedule fire, or webhook (future). |
| **Schedule** | Cron expression on a workflow that fires runs automatically. |
| **Plan** | Subscription tier: free / starter / pro / enterprise. Drives feature gates + rate limits. |
| **Dunning** | The sequence of payment-retry attempts when an invoice fails to charge. |
| **PKCE** | Proof Key for Code Exchange — RFC 7636. Our OAuth2 flow's anti-CSRF mechanism. |
| **Refresh-token rotation** | Re-issuing a refresh token on every use; the old one becomes invalid. Detects token theft. |
| **Dead-letter queue (DLQ)** | Where messages go when they've exceeded retry limits. Requires manual ops attention. |
| **Idempotency key** | A unique identifier on a request that lets us dedupe replays. |
| **mTLS** | Mutual TLS — both sides of a connection authenticate. Used for internal service-to-service. |
| **SSO** | Single Sign-On. Admin UI is gated behind corporate SSO at the load balancer. |
