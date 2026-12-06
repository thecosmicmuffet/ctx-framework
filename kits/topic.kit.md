# Kit: topic

- **Token:** `:`
- **Status:** implemented (`commands/topic.ps1`)

## Purpose

Expandable detail nodes. State stays thin; depth lives in topics that a session
opens only when its work touches them. Each topic is a save point for a line of
thought, and topics act as attractors that organize the search space.

## Shape

```
<project context>/
  state.dat          thin: phase, focus, blockers
  topics/<name>.md   one self-contained topic each
  archive/topics/    topics that are finished but worth keeping
```

A topic file:

```
# <Topic>
## Summary         one paragraph: what it covers and why it matters
## Current State   what is true now
## Key Decisions   ids from decisions.json, or inline if local to the topic
## Details         as much depth as needed
## Related         other topics and decisions
```

```
ctx topic                       list topics with one-line summaries
ctx topic <name>                expand one topic
ctx topic new <name> [--summary "..."]
ctx topic archive <name>
```

## Limits

- One topic, one line of thought. Split a topic that needs two summaries.
- The summary must stand alone; a session may read only that.
- Archive rather than delete: a finished topic is still a good launching point.
