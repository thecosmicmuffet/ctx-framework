# Kit: decision

- **Token:** `+`
- **Status:** implemented (`commands/decision.ps1`)

## Purpose

Keep the decisions that shape a project as structured records, with enough of
the *why* to survive later sessions, and let a mind query only the ones that
matter to what it is touching now.

## Why it exists

A decision recorded as a sentence in a long markdown file gets re-litigated,
because the next session cannot find it or cannot see what was rejected and why.
Tagged records let a session ask "what has been decided about X?" and read three
entries instead of the whole history.

## Shape

`decisions.json` in the project's context is the source of truth. Each record:

```
id            short stable slug, used to cross-reference
title         one line
date          when it was decided
status        proposed | accepted | deprecated | rejected
tags          the areas it touches
context       what forced the choice
decision      what was chosen
alternatives  what was not chosen, and why each was rejected
rationale     why this one
consequences  positive and negative, honestly
confidence    high | medium | low
related       ids of decisions it depends on or supersedes
```

```
ctx decision                    list decisions (summary)
ctx decision <id>               show one in full
ctx decision --tag <tag>        filter by area
ctx decision --status accepted  filter by status
ctx decision add ... / update ... / remove <id>
```

A `decisions.md` view may be generated for humans; it is never the source.

## Limits

- Record the rejected alternatives. A decision without them invites a rerun.
- Supersede, do not delete: mark the old record `deprecated` and link the new one.
- Low confidence is allowed and useful. Say so rather than overstating.
