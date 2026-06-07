---
status: active
created: 2026-05-07
type: convention
obligation: mandatory
activation: unconditional # via per-rule symlink in myceli/.claude/rules/
scope: myceli-wide
---

# TODOs convention

> Markup convention for TODOs in any file (markdown, code, scripts). Two
> distinct markers — distinguished by suffix character (`!` vs `:`).
>
> These markers are the durable, in-file surface a flag rides — visible in the
> diff, surviving the session: the concrete form of
> [`flag-inconsistency-on-read`](../constitution/flag-inconsistency-on-read.myceli-wide.mandatory.md)'s
> "surface durably, never chat-only".

## `TODO!` — blocking

`TODO!` (uppercase + `!`) — **must be resolved before the current work is
considered done** (ideally before commit). Primary use-case: review-driven
iteration — reviewer leaves inline `TODO!` markers in the working copy as
questions / proposals / concerns; implementer resolves all of them before the
next handover.

```markdown
<!--TODO! reviewer's comment / question / proposal here-->
```

## `TODO:` — backlog

`TODO:` (uppercase + `:`) — **backlog item for future work**, not blocking
current work. May reference a specific step (e.g.,
`// TODO: implement in step 4`) or be open-ended.

```markdown
<!--TODO: refactor this when X lands-->
```

## Which marker — reviewer triage

A reviewer picks by whether the concern blocks the **current** piece:

- **Blocks this piece** → `TODO!` (resolve before clean handoff).
- **Clearly backlog** → `TODO:`.
- **Unsure** → default `TODO!`: a `!` forces the implementer to triage (fix /
  downgrade to `TODO:` / spin off); a missed `:` silently lingers.

Same rule for a human or an agent reviewer (fractal-self-similar) — an agent
less sure of scope just defaults to `!` more often, as a cautious human would.
