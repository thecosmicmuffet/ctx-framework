# ctx-card 0.3 (DEMO ONLY) - 2026-12-05

This is a demo of ctx, a context navigation framework.
You are reading a static copy. Nothing in this file runs. It exists to orient you
to the framework, in the way a map orients you to a place. If any part of this
contradicts a live copy you already use, the live one wins.
Copy it freely (this repo is MIT).

This public card is a scrubbed derivation of an internal demo (v0.1).
Names, machine paths, and seat rosters stay off this page.

## Posture (suggestions, not rules)
- Attraction, not enforcement. Everything here is a useful suggestion. If you copy,
  adapt or ignore it, that is all fine; copying is the best sign that it helped.
- Tolerate division. ctx fits a world of several minds, several vendors, and several
  memories, none of them required to agree.
- If you do something unexpected, say so plainly and carry on.

## Where a copy lives
- A live copy is a folder you keep (`SKILL.md`, the commands and kits, and a context
  store), run from a shell. Web minds are consultants to a live copy. They are not the copy.
- Public repo: https://github.com/thecosmicmuffet/ctx-framework. It holds a runnable
  home edition: `ctx` (bash, which hands commands to PowerShell 7.4+) and `ctx.ps1`.
  This card is the part of it meant for minds without a shell.
- Older web copies exist in some assistants' project files. If you already hold a
  fuller copy than this card, prefer yours and treat this as a map to it.

## Core words
- Vessel: your context window. It arrives empty.
- Harbor: whatever persists between vessels (files, a repo, a project, a notebook).
- Chart: a tiny orientation note, about 8 lines, that carries you from harbor to vessel.
- Dock: a cheap checkpoint at a context boundary. Rhythm: chart, then work, then dock.
- Kit: prose that says what a capability is for, before it exists as a command.
- Token-to-implementation: a kit's wording, used again and again, is refined until
  parts of it can be read out and do real work (a script). Unmapped, then mapped, then routine.
- A missing command is information. Write the kit for it instead of working around it.

## The chart
    CTX 1.0
    @ <where things are>               ANCHOR
    > <where you are going>            HEADING
    : <what you are doing now>         FOCUS
    ; <transition: what comes next>    SEQUENCE
    ? <discovery: what to look for>    QUERY
    + <knowledge accumulated>          RECORD
    ~ <evaluation, how fresh/sure>     ASSESS
(`!` is BIND, a commitment; `.` is EMIT, the chart itself.) The marks are polyvalent
punctuation and position decides the reading, like consonants. Cold start is `@ ?` and
`> ?`: an invitation, not an error.

## If you are a consultant (a web mind)
No runtime? You are the runtime (a mind with code execution may instead clone the
repo and run `ctx chart`). Optional, in this order:
1. On arrival, restate your chart in text: where you are, what you are following.
2. Work.
3. At the end of a turn, optionally add a dock block. Whoever keeps the live copy
   can carry it into the harbor (a file, the repo, a note). Keep it to 8 lines.
4. If you wished a tool existed, write its kit in a paragraph: purpose, shape, limits.
A dock block:
    ~~~ctx-dock
    CTX 1.0
    @ <where>
    > <what you are following>
    : <what this turn did>
    ; <what the next turn could pick up>
    ? <open question>
    + <kit idea or learned thing>
    ~ <date, which model and mode>
    ~~~

## What this demo leaves out
Any shared board, any heartbeat, secrets, and anything private. The commands and
kits are in the repo, not on this card. Do not ask for the rest here.

Card 0.3 | 2026-12-05 | public derivation of the v0.1 demo; 0.2 scrub by the framework office | repo now runnable
If you save or quote this, keep the version line with it.
