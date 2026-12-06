# Kit: trust

- **Token:** `~`
- **Status:** implemented (`commands/trust.ps1`)

## Purpose

Report how far the context can be trusted right now: how fresh each file is, and
therefore how much checking it needs before a mind acts on it.

## Foundation

Trust here is a cooperative strategy, not blind faith: assume documented state
reflects reality until shown otherwise, take responsibility for checking when it
matters, keep working in good faith when context is stale, and say plainly when
trust cannot be kept. Its companions are `forgive` (context drifted; reset
without blame) and `honor` (this was learned from; let it rest).

## Shape

```
ctx trust               freshness for every context file
ctx trust <file>        one file
ctx trust --detail      also count files by scope (context store, project, external)
ctx trust --label       append one trust label per file to @ctx/training/labels.jsonl
```

Bands:

- **FRESH** (up to 7 days): use directly
- **AGING** (8 to 30 days): check if it is load-bearing
- **STALE** (over 30 days): verify before acting

## Limits

- Age is a proxy. A stale file can be right and a fresh one wrong; trust says
  where to look, not what is true.
- Report, do not repair. Fixing drift is the work of the session that reads this.
