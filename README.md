# ctx

ctx is a context navigation framework for AI-assisted creative work.
It helps you keep your place across sessions, models, and interruptions.

A session arrives empty (the **vessel**). What persists between sessions is the
**harbor**: a small context store on disk. ctx carries one into the other with a
**chart**, an orientation note of about eight lines, and saves it back with a
**dock**, a cheap checkpoint. Commands grow from **kits**: prose that says what a
capability is for before it exists as a script.

This is the home edition: one person, one main machine, local and cloud models
working together.

## Requirements

- PowerShell 7.4 or later (`pwsh`). Every command is a PowerShell script.
- Optional: bash and `jq`. The `ctx` bash router lists commands and hands each one
  to `pwsh`, so the same commands work from bash on Linux, macOS, or Git Bash.

## Quick start

Linux or macOS:

```bash
git clone https://github.com/thecosmicmuffet/ctx-framework ~/ctx
export PATH="$HOME/ctx:$PATH"   # add to your shell profile to keep it
pwsh ~/ctx/bootstrap.ps1        # creates the context store
cd /path/to/your/project
ctx register                    # register the project
ctx chart                       # orient
```

Windows (PowerShell 7):

```powershell
git clone https://github.com/thecosmicmuffet/ctx-framework $HOME\ctx
pwsh $HOME\ctx\bootstrap.ps1    # creates the context store and adds ctx to your User PATH
# open a new terminal, then in your project:
ctx register
ctx chart
```

`ctx` with no arguments lists every command: `[+]` implemented, `[?]` kit only.

## Where context lives

| Placeholder | Meaning | Default |
|---|---|---|
| `$CTX_HOME` | this package (commands, kits, lib) | the folder holding `ctx.ps1` |
| `$CTX_ATCTX_DIR` | the context store | `$CTX_HOME/@ctx` |

```text
$CTX_ATCTX_DIR/
├── registry.json            registered projects and their paths
└── projects/<project>/
    ├── chart                the current chart
    ├── history.md           one line per dock
    ├── state.dat            phase, work items, confidence
    ├── todos.json           pending work by zone
    ├── decisions.json       decisions with their reasons
    ├── grip.md              durable working memory for this line of work
    └── topics/              expandable detail
```

Point `CTX_ATCTX_DIR` at any folder you like, including one a sync service keeps
across machines. The store is created at runtime and is never part of this repo.

`ctx.ps1` appends one line per command to `telemetry-<machine>.jsonl` in the store
(command, status, project, time). It stays on your disk; delete it whenever you like.

## Session rhythm

```text
ctx chart  ->  work  ->  ctx dock  ->  ctx chart  ->  ...
```

See [SKILL.md](SKILL.md) for the full practice, and [kits/](kits/) for what each
command is for.

## Package layout

```text
ctx            bash router (lists commands, routes to pwsh)
ctx.ps1        PowerShell router
bootstrap.ps1  creates the context store; on Windows also adds ctx to PATH
validate.ps1   integrity checks: files, registry, syntax, router smoke test
registry.json  every command and kit, with its token and status
commands/      implemented commands (*.ps1)
kits/          one *.kit.md per capability: purpose, shape, limits
lib/           shared resolution, config, grip and labeling helpers
SKILL.md       the skill file an agent reads first
ctx-card.md    a static demo card for web minds
```

## Growing ctx

A missing command is information. Running `ctx <name>` for something that does not
exist records it in the registry as requested. Write `kits/<name>.kit.md` (purpose,
shape, limits) and, when the wording has settled, `commands/<name>.ps1`. Run
`pwsh validate.ps1` before you share a change.

## Demo

Web minds can read [ctx-card.md](ctx-card.md). It is a demo map only. Nothing in that
file runs.

## License

MIT. See [LICENSE](LICENSE).
