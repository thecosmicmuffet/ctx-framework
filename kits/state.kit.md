# Kit: state

- **Token:** `:`
- **Status:** implemented (`commands/state.ps1`)

## Purpose

The current state of a project as structured data: its phase, its work items,
and where confidence is high or low. A mind queries the slice it needs instead
of reading a whole state document.

## Why it exists

Prose state files drift and get read in full every time. Structured items with
tags and confidence let a session ask "what is blocked?" or "where are we
unsure?" and get a short answer.

## Shape

The project's `state.dat` (JSON) is the source of truth:

```
phase         one line: where the project is in its arc
updated       date
work_items    id, title, status (active | next | blocked | completed),
              tags, confidence, blockers
confidence    lists of areas known well, partly, or poorly
```

```
ctx state                      summary: phase, active work, confidence counts
ctx state items <query>        work items matching a tag or word
ctx state phase "<phase>"      set the phase
ctx state add --id <id> --title "<title>" [--status ...] [--confidence ...]
ctx state update <id> ...      change status, confidence or blockers
ctx state remove <id>
ctx state set|get|unset <key>  small named values
```

## Limits

- Query, do not read whole files. Update through the command, not by hand.
- Low confidence is a feature: it tells the next session where to look first.
- State is about the project. A session's own working memory belongs in `grip`.
