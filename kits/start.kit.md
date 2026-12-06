# Kit: start

- **Token:** `>`
- **Status:** implemented (`commands/start.ps1`)

## Purpose

A deterministic entry point when the chart alone is not enough: project
identity, current phase and work, the nearest todos, and what to run next. It
replaces exploring files at the start of a session.

## Design principle

Information concealment. Show the minimum needed to begin and point at the
command that gives more. Each command in the chain is cheap on its own:

```
ctx chart         about 60 tokens: where am I
ctx start         a screen: what is in front of me
ctx state         more: the work items and confidence
```

## Shape

```
ctx start
```

## Limits

- After a recent dock, prefer `ctx chart`; start is for when orientation is thin.
- Start reads; it never writes state.
