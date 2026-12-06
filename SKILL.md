---
name: ctx
description: Context navigation framework for home use. Run `ctx chart` to orient, then use ctx commands instead of reading context files directly.
license: MIT
---

# ctx Skill (Home Edition)

ctx is a framework for **personal context continuity**.
It helps an AI-assisted workflow keep its place between sessions, interruptions, and model changes.

## First move: descent

When a new session begins, start with:

```powershell
ctx chart
ctx scent read
```

- **chart** answers: where am I?
- **scent** answers: what recent signals should I know before acting?

If you are inside a registered project, chart resolves to that project.
If not, chart shows the broader home workspace.

## Home model

This edition assumes:

- one person
- one main machine
- local and cloud models working together
- no multi-machine dispatch layer
- no enterprise work queue

The goal is not orchestration across machines.
The goal is **durable personal orientation**.

## Core philosophy

### Vessel / harbor

- **Vessel** = the active context window
- **Harbor** = the persistent context store
- **Chart** = the compact bridge between them

A session arrives empty. The chart helps it re-enter quickly.

### Descent

Descent means moving from uncertainty toward situated work:

1. `ctx chart`
2. `ctx scent read`
3. `ctx state`
4. `ctx todos`
5. act
6. `ctx dock`

### Heartbeat

- **Chart** is the heartbeat.
- **Dock** is the checkpoint.

Use them often. They are cheaper than rebuilding orientation from scratch.

### Commands grow through use

If a command is missing, that is information.
Grow the command from a kit rather than bypassing the framework.

## Runtime layout

Two locations matter. Both are placeholders; set them to suit your machine.

- `$CTX_HOME`: this package (`ctx`, `ctx.ps1`, `commands/`, `kits/`, `lib/`).
- `$CTX_ATCTX_DIR`: the context store. Defaults to `$CTX_HOME/@ctx`.

```text
$CTX_HOME/
├── SKILL.md
├── ctx              (bash router; hands commands to pwsh)
├── ctx.ps1          (PowerShell router)
├── bootstrap.ps1
├── registry.json    (commands and kits)
├── commands/
├── kits/
└── lib/

$CTX_ATCTX_DIR/
├── registry.json    (registered projects)
└── projects/
    └── my-project/
        ├── chart
        ├── history.md
        ├── state.dat
        ├── todos.json
        ├── decisions.json
        └── grip.md
```

The store is created at runtime by `bootstrap.ps1` or `ctx register`.
It is not part of the distributable package.

Run commands as `ctx <command>` from bash or PowerShell 7.4+, or
`pwsh $CTX_HOME/ctx.ps1 <command>` when `ctx` is not on your PATH.

## Practice rules

- Use ctx commands for context operations.
- Prefer `ctx chart` over a long orientation ritual.
- Prefer `ctx dock` over waiting until context is overloaded.
- Do not manually edit runtime files if a command exists for the task.

## Suggested session rhythm

```text
chart → work → dock → chart → work → dock
```

## Key commands

- `ctx chart` — compact orientation
- `ctx dock` — checkpoint
- `ctx start` — fuller orientation when needed
- `ctx state` — current project state
- `ctx todos` — pending work
- `ctx decision` — important decisions
- `ctx topic` — expandable topic notes
- `ctx search` — search context
- `ctx trust` — freshness / confidence view
- `ctx session` — named persistent sessions
- `ctx grip` — durable wedge memory
- `ctx pack` / `ctx unpack` — portable context handoff
- `ctx finish` — close an iteration when the heading changes
- `ctx register` — register the current directory as a project

## Kits

Each command has a kit in `kits/` that says what it is for, its shape, and its
limits. Some kits have no command yet (`ctx` lists them as `[?]`); running one
prints the kit. That is the token-to-implementation rule: the wording comes first,
and is refined through use until parts of it can become a script.

Remember: **chart is the heartbeat, dock is the checkpoint.**
