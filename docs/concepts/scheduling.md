# Scheduling

Workflows fire on a cron schedule. The engine runs ONE scheduler instance at a time across the cluster (leader election via Redis lock).

## Schedule format

Standard 5-field cron (UTC, timezone support on roadmap):

```
*/5 * * * *      # every 5 minutes
0 9 * * MON      # 9am every Monday
0 0 1 * *        # midnight on the 1st of every month
```

## Catch-up

If the scheduler was down for several minutes, we do NOT fire multiple times to catch up. Single fire on next tick.

## Limits

- Minimum interval: 1 minute
- Max concurrent scheduled runs cluster-wide: 1000 (queued above that)

## Full details

[acme-workflows-engine/docs/scheduling.md](https://github.com/ozinkovskyi/acme-workflows-engine/blob/main/docs/scheduling.md)
