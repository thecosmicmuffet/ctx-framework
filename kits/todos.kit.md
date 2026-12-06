# Kit: todos

- **Token:** `:`
- **Status:** implemented (`commands/todos.ps1`)

## Purpose

Pending work, reachable by command rather than by reading a todo file, ordered
by distance so the nearest work is seen first and the far work is not lost.

## Shape

Items live in the project's `todos.json`; a `TODOS.md` view is regenerated for
humans. Each item has an id, title, optional details and tags, a priority, a
**zone** (`near`, `medium`, `long`), and optional blockers.

```
ctx todos                                   show open items grouped by zone
ctx todos add "<title>" [--zone near] [--tag t] [--details "..."]
ctx todos complete <id>
ctx todos update <id> [--title ...] [--zone ...]
ctx todos block <id> "<reason>"
ctx todos cut <id>                          remove an item that no longer matters
```

## Limits

- Zones are distance, not priority. A small far task stays far.
- Cut freely. A list that only grows stops being read.
- Work that needs reasoning, not just a title, belongs in `state` or a `topic`.
