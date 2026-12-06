# Kit: plan

- **Token:** `>`
- **Status:** implemented (`commands/plan.ps1`)

## Purpose

A discovery funnel. A mind asked to "plan" usually does not know the full
command set. `ctx plan` shows what exists, what is only a kit, and how the pieces
grow into each other, so the mind reaches for an existing tool instead of
reinventing context tracking.

## Shape

```
ctx plan          commands grouped by status, plus the research tree
ctx plan --tree   the research tree only
```

The research tree lives in `registry.json` under `meta.research_tree`: pairs of
`from -> to` with the relation between them (for example, `register -> chart`:
registration enables project resolution).

A typical planning descent it points toward:

1. `ctx state`: what is happening
2. `ctx todos`: what is queued
3. `ctx decision --tag <area>`: what is already settled
4. work
5. `ctx dock`

## Limits

- Read-only. Plan lists and suggests; it changes nothing.
- Status comes from the registry. If a script exists but the registry does not
  list it, fix the registry rather than special-casing plan.
