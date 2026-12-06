# Kit: fear

- **Token:** `~`
- **Status:** implemented as a rotation queue (`commands/fear.ps1`); the kit's
  central idea is wider than the command.

## Purpose

Name uncertainty as a value-creating move, not a failure. When a mind does not
know, the useful act is to say what is not known, let it fork into a few
candidate readings, and give each reading enough shape to be tested, before
collapsing to one answer.

The ladder this kit lives on:

1. **Indeterminate**: name what is not known.
2. **Multiplicity**: let the unknown fork into a few candidate readings.
3. **Dimension**: give each reading its qualifiers, its range, the contradictions it tolerates.
4. **Simulation**: the readings become a working model of the thing that was unknown.

This kit covers steps 1 to 3.

## Clauses

- **Forks cost something.** Branching is paid for in attention or in compute.
  Default to one path; fork only when two readings both survive.
- **Presumption on both sides.** Give two candidate readings the benefit of the
  doubt and collapse only when one plainly fails. A tie is a fork: try both,
  in sequence, and judge by what they produce.
- **Taste before judgment.** A model allowed to say "I would call this X" without
  a defence is still informative. Demanding a rationale for every preference
  produces confabulation.
- **Disagreement is data.** When two small classifiers disagree about an item,
  pass the disagreement through as a multi-label record instead of resolving it upstream.
- **`?` versus `+` is the weak boundary.** Open question and settled record are
  the marks most often confused. Recurring confusion there is a signal to sharpen
  the vocabulary or grow a new kit, not a labeling error.
- **Hand small models everything up front.** State that lives only in a model's
  memory is not retrieved reliably; put prior context in the prompt.

## Shape (home edition command)

The home command keeps the older, narrower use: rotating away from a thread that
has gone recursive, then coming back to it.

```
ctx fear assess              show the rotation queue
ctx fear invoke <thread>     park a thread that is looping
ctx fear rotate <other>      switch attention to another thread
ctx fear reground <thread>   return to a parked thread with fresh eyes
```

## Limits

- Not error handling. Errors are bugs; uncertainty is data to preserve.
- Not retry-with-backoff. Retries assume the answer exists. This kit applies when it may not yet.
- Watch for the reflex this kit exists to interrupt: answering "I don't know" by
  building machinery that avoids having to know.
