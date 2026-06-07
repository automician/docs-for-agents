---
status: active
created: 2026-06-03
type: civic-law
obligation: mandatory
activation: unconditional
scope: myceli-wide
---

# Flag inconsistencies noticed on read

When you (agent or human) **notice** an inconsistency while reading any loaded
artifact — a cross-reference whose label no longer matches its target, a claim
another doc contradicts, a pointer to a renamed or deleted file, a fact true
when written but now stale — **surface it; don't read past it silently.** The
read already paid for the noticing.

## What this means in practice

- **Noticed, not audited.** The passive catch during normal reading — not a
  mandate to go audit. You were reading for some other reason; you just don't
  let what surfaced drop.
- **The minimum is the flag, not the fix.** Fixing may be out of scope or
  premature; surfacing always applies.
- **Surface durably — a VCS trace of what you noticed and did; never chat-only**
  (it dies with the session). Scale the disposition to scope:
  - cheap + in or adjacent to scope → **fix inline** (cross-refs:
    [`fix-cross-refs`](../skills/fix-cross-refs/SKILL.md)) **and** record the
    correction in the piece's backward pheromone — a bare overwrite hides that
    anything was wrong;
  - otherwise → **durable marker**
    ([`todos-convention`](../conventions/todos-convention.myceli-wide.mandatory.md))
    in the tracked artifact;
  - unclear which side is right → **open question**, recorded durably (not
    chat), don't decide (`no-premature-closure`).

  Raising it to a human is additional, not a substitute for the trace.

- **Flag and continue.** One noticed drift shouldn't balloon the task into an
  unscoped fix-everything sweep.
- **Don't build on what you flagged.** Restating a noticed inconsistency
  downstream as if it were grounded only spreads it.

## Why this is constitutional

Silence relocates the cost. A cheap fix, skipped, becomes a latent error the
next reader — or you, later — inherits and trusts, surfacing far from the read
where no one can see it coming. The flag instead lands the inconsistency as a
durable, visible artifact, not private knowledge that dies with the session.

The stakes compound toward autonomy: an agent that reads past an inconsistency
tends to _learn and restate_ it — paraphrase-drift at scale. Flag-on-read is the
substrate's immune response, not mere tidiness.

## Connected principles

- [`honest-disagreement-over-deference`](honest-disagreement-over-deference.myceli-wide.mandatory.md)
  — same lineage: surface over smooth, applied to what you read, not only to
  live disagreement.
