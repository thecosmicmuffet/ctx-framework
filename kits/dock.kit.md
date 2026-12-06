# Kit: dock

- **Token:** `;` (writes a `.` line)
- **Status:** implemented (`commands/dock.ps1`, which calls `chart --dock`)

## Purpose

A cheap checkpoint at a context boundary. Dock collapses the old
"finish, then start" seam into one move: emit the chart, save it, add one line of
history. The chart is the handoff and the next session's briefing at once.

## Why it exists

The most expensive moment for ceremony is the moment context is nearly full.
A long handoff written then costs the most and is read the least. Dock costs
about sixty tokens, so it can happen often.

```
dock   = fuel stop, same heading
finish = arrived at port, new heading possible
```

## Shape

```
ctx dock                  checkpoint the current chart
ctx dock "note"           checkpoint with a short note
```

Writes:

1. the project's `chart` file
2. one line in the project's `history.md`: date, goal, focus, next

Does not write a handoff document, a state rewrite, or a next-session prompt.
The chart already is the prompt.

## Limits

- Reuse chart output. Never invent a second summary format.
- One line of history per dock. Long notes belong in `topic` or `decision`.
- Dock assumes the work continues. Use `finish` when the heading changes.

## Growth

History may later keep only the newest entries live and fold older ones into a
monthly archive, collapsing repeats into ranges.
