# Workflows

A **workflow** is a definition of a multi-step process. A **run** is one execution of that definition with a specific input.

```
Workflow (template)  ──► WorkflowRun (instance, status: queued|running|succeeded|failed|cancelled)
                                      └─► StepRun (one per step in the workflow)
```

## Statuses

Workflow:
- `DRAFT` — created but not active; cannot be triggered
- `ACTIVE` — can be triggered manually or by schedule
- `PAUSED` — scheduled fires are suppressed; manual triggers still work
- `ARCHIVED` — read-only; no triggers

Run:
- `QUEUED` — created, waiting for an executor
- `RUNNING` — at least one step is in progress
- `SUCCEEDED` — terminal: all steps succeeded
- `FAILED` — terminal: at least one step failed
- `CANCELLED` — terminal: user requested cancellation

## Triggers

Three ways to trigger a workflow:

1. **API call**: `POST /v1/workflows/{id}/runs` with optional `input` payload. Synchronous return = the run is queued.
2. **Schedule**: cron expression on the workflow. Fires automatically.
3. **Webhook**: external system POSTs to a per-workflow webhook URL (future — not yet shipped).

## Input + output

Each run has:
- `input` — JSON blob the caller provides
- `output` — JSON blob the LAST step's `output` populates `ctx.vars`

Steps reference inputs/vars via `{{input.foo}}` / `{{vars.bar}}` syntax in their config.

## See also

- [Step types](./steps.md)
- [Scheduling](./scheduling.md)
- [Engine docs](https://github.com/ozinkovskyi/acme-workflows-engine/tree/main/docs)
