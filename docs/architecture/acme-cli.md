# acme-cli

Command-line interface for the Acme Workflow platform. Built for power users + CI/CD pipelines.

**Source**: [github.com/ozinkovskyi/acme-cli](https://github.com/ozinkovskyi/acme-cli)
**Language**: Go

## Install

```bash
brew install ozinkovskyi/tap/acme-cli
```

## Common commands

- `acme login --api-key <key>`
- `acme workflows list`
- `acme workflows run <id> --input '{...}'`
- `acme users me`

## Talks to

Only the public REST API via [acme-api-gateway](./api-gateway.md). Doesn't reach internal services directly.

Full reference: [command-reference.md](https://github.com/ozinkovskyi/acme-cli/blob/main/docs/command-reference.md).
