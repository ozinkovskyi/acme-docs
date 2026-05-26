# Oncall rotation

## Schedule

One primary + one shadow, weekly rotation. Handoff Mondays 09:00 UTC. PagerDuty maintains the live schedule.

## Primary responsibilities

- Acknowledge PagerDuty alerts within SLA (5 min SEV-1, 30 min SEV-2).
- Read `#incidents` Slack channel daily.
- Drive incident resolution OR delegate to the right team if it's not in your service area.
- Write the SEV-1/SEV-2 postmortem (with help from the responding engineers).

## Shadow responsibilities

- Cover the primary's gaps (sleeping, meetings, etc).
- Run the postmortem meeting (so the primary can focus on the incident itself).

## Tools

- PagerDuty for alerts
- `#incidents` Slack channel for coordination
- [Incident response process](./incident-response.md)
- [acme-docs](https://github.com/ozinkovskyi/acme-docs) for per-service runbooks

## Compensation

Oncall is paid (per company policy doc). Tracked weekly via the oncall log in HR's system.
