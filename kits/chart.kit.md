# Kit: chart

- **Token:** `?` (the chart itself is emitted with `.`)
- **Status:** implemented (`commands/chart.ps1`)

## Purpose

The chart is the smallest orientation any mind can read: about eight lines that
carry a fresh context window (the *vessel*) from the persistent store (the
*harbor*) to useful work, without ceremony. If a session reads nothing else, it
reads the chart.

## Design intent

The marks are polyvalent punctuation, read by position, the way a consonantal
script leaves the vowels to the reader. Each line has one job; any line may be
missing. A missing line is information, not an error.

```
CTX 1.0
@ <where things are>          ANCHOR   location, project, file count, staleness
> <where you are going>       HEADING  the active goal
: <what you are doing now>    FOCUS    the current step
; <what comes next>           SEQUENCE the next step or checkpoint
? <what is missing>           QUERY    a need, a blocker, an open question
+ <what else is known>        RECORD   other goals, accumulated knowledge
~ <how fresh or sure>         ASSESS   budget, freshness, confidence
```

`!` (BIND) marks a commitment or an interrupt. `.` (EMIT) is the chart as a
checkpoint.

**Cold start** is three lines, and it is an invitation:

```
CTX 1.0
@ ?
> ?
```

Any mind reading that knows to ask or to scan.

## Shape

```
ctx chart                 emit the chart for the current project (or the home view)
ctx chart <project>       emit another registered project's chart
ctx chart --set "> goal"  replace one line by its leading mark
ctx chart --write         save the chart into the project's context
ctx chart --dock          checkpoint (see dock.kit.md)
```

Resolution: the registered project whose path contains the current directory,
then a matching git remote, then the home view listing all projects.

## Limits

- At most eight lines and roughly sixty tokens. A chart that grows stops being read.
- Deterministic plain text. No colour codes in saved charts, no prose paragraphs.
- The chart orients; it does not replace `state`, `todos` or `decision`.
- Small local models must be able to read and write it.

## Growth

Signal scanning on cold start (git roots, project manifests, packed archives)
can list what it finds under `@ ?` and suggest `register` or `unpack`.
