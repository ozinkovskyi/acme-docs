# Incident response

## Severity levels

| Sev | Definition | Response time | Examples |
|---|---|---|---|
| SEV-1 | Customer-facing outage; API unavailable | 5 min | Gateway down; auth-svc down |
| SEV-2 | Major degradation; subset of features affected | 30 min | Stripe webhooks failing; notifications backed up |
| SEV-3 | Minor degradation or warning signal | 4h | Elevated 5xx rate on one endpoint |

## Process

1. **Detect** — PagerDuty alert OR customer report OR oncall watchful eye.
2. **Acknowledge** — within the response time above. Write a 1-line summary in `#incidents`.
3. **Stabilize** — rollback recently-deployed changes if causation is plausible; failover; restart; whatever stops the bleeding.
4. **Diagnose** — only AFTER stabilization. Logs, metrics, traces.
5. **Postmortem** — for SEV-1 + SEV-2, blameless retro within 5 working days. Action items tracked.

## Per-service runbooks

- [acme-auth-svc/runbook](https://github.com/ozinkovskyi/acme-auth-svc/blob/main/docs/runbook.md)
- [acme-billing-svc/runbook](https://github.com/ozinkovskyi/acme-billing-svc/blob/main/docs/runbook.md)
- [acme-notifications-svc/runbook](https://github.com/ozinkovskyi/acme-notifications-svc/blob/main/docs/runbook.md)
- [acme-workflows-engine/runbook](https://github.com/ozinkovskyi/acme-workflows-engine/blob/main/docs/runbook.md)

## Common signals

- Gateway 5xx rate spike — usually a downstream service issue; check the downstream's `/health` first.
- All endpoints timing out — usually Redis (used for rate limiting + leader election). Check `redis-cli PING`.
- Workflow runs stuck in `RUNNING` — engine worker crash mid-run. See engine runbook.
- Stripe webhook signature errors — `STRIPE_WEBHOOK_SECRET` rotation needed. See billing runbook.
