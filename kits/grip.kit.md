# Kit: grip

- **Token:** `@`
- **Status:** implemented (`commands/grip.ps1`, `lib/grip.ps1`)

## Purpose

Durable working memory for a *wedge*: a line of work or a role that outlives any
one session. The chart says where you are in about sixty tokens. Grip says what
you were doing and why, in a few thousand, so a new session (or the same one
after its context was compacted) resumes with its situation intact.

## Why it exists

Sessions are mortal. Context windows fill, runtimes compact, conversations close.
A wedge persists across many of them. Without grip, each new session in a wedge
starts with amnesia and rebuilds from scattered files.

## Shape

One structured markdown file per wedge, `@ctx/projects/<wedge>/grip.md`:

```
## Wedge                 what this line of work is, and its conventions
## Active Focus          one to three lines of current attention
## In-flight             work started and not yet landed
## In-flight Decisions   choices with their reasons ("X because Y, not Z")
## Open Questions        what is unresolved
## To Next Incarnation   notes for whoever picks this up next
## Notes (raw)           append-only, one line per event
```

```
ctx grip                     show the grip with size stats
ctx grip init                create it (idempotent)
ctx grip note "text"         append a timestamped raw note
ctx grip set <section> "..." replace one section
ctx grip stats               size against budget
ctx grip --wedge <id> ...    work on another wedge (default: current project, else "home")
```

**Resurrection order** at the start of a session: read grip, then `ctx chart`,
then `ctx scent read`, then begin. Wedge memory grounds you before world state
is interpreted.

## Limits

- Working memory, not a log. Crystallize raw notes into sections; do not let it grow.
- Keep it near 3k tokens. Past about 5k, sessions start skipping the read.
- Only the wedge's own session writes its grip. Signals to other wedges go through `scent`.
- If the store is synced across machines, two live sessions in one wedge can
  overwrite each other. Prefer one active session per wedge.
