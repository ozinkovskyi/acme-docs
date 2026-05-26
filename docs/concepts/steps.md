# Steps

A **step** is one unit of execution inside a workflow. Steps run sequentially by default.

## Built-in step types

| Type | What it does |
|---|---|
| `HTTP` | Outbound HTTP request (GET/POST/etc) |
| `TRANSFORM` | Reshape data in the run context |
| `BRANCH` | Conditional (currently stub-only) |
| `DELAY` | Sleep up to 5 min |

Complete step semantics + config schemas: [acme-workflows-engine/docs/step-types.md](https://github.com/ozinkovskyi/acme-workflows-engine/blob/main/docs/step-types.md).

## Context

Each step receives a `ctx` object:

```python
ctx = {
  "input": {...},          # run-level input
  "vars": {...},            # values set by TRANSFORM steps
  "steps": [step0_output, step1_output, ...]
}
```

Variables are referenced via `{{path.to.value}}` in step config.

## Failure semantics

If any step fails, the whole run fails. The remaining steps don't execute. Future v4 will support `onError` branching.

## Custom step types

Custom step types are not currently supported. Engineering is gathering use cases — see the [step-types backlog](https://github.com/ozinkovskyi/acme-workflows-engine/issues?q=label%3Astep-types) in the engine repo.
