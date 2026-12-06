# Kit: search

- **Token:** `?`
- **Status:** implemented (`commands/search.ps1`)

## Purpose

Search a project's context (state, decisions, history, topics) for a term and
show enough nearby lines to re-enter the thought, plus hints about related terms.
It is wedge-shaped: start narrow, widen only when needed.

## Disambiguation

- `ctx search <term>`: text inside the **context store** (this kit)
- `find` / `where` (kits): files and symbols inside the **codebase**
- `locate` (kit): which **project or clone** this session is attending to

## Shape

```
ctx search <term>            matches with two lines of context each
ctx search <term> --depth N  more or fewer context lines
ctx search <term> --expand   also list identifiers found near the matches
ctx search <term> --case     case-sensitive
ctx search <term> --full     do not cap the output
```

Output names the file and line, marks the matching line, and ends with a count.

## Limits

- Scope is the context store, not the codebase.
- Keep default output under about fifty lines.
- Exit 0 when something matched, 1 when nothing did, so scripts can branch on it.
