---
status: active
created: 2026-05-15
type: civic-law
obligation: mandatory
activation: unconditional # via per-rule symlink in myceli/.claude/rules/
scope: myceli-wide
---

# Foundational properties of myceli's coordination substrate

Myceli is **governance**, not orchestration — a substrate where autonomous
agents and humans coordinate on **"units of work that bring user value"**
without central command. Different workflows (tight-collab in early phases,
autonomous in mature multi-agent operation, hybrid in between) realize
**different subsets** of the properties below; the substrate must support all of
them so workflows can be designed for any point on the spectrum, for any domain
(code, text, video, research, social campaigns — domain-agnostic).

**The substrate provides:**

- **clearly formalized for repeatability** — patterns codified in conventions /
  rules; agent-readable; replayable.
- **reviewable for quality** — clear review boundaries (sized per human or
  agent-reviewer capacity, with explicit "reviewed vs not" distinction).
- **AI-native** — work breakable into units small enough for one agent action of
  good-enough quality.
- **version-controlled** — durable history; every change preserved.
- **trackable** — granular audit trail (blame / bisect / rollback at fine
  scale).
- **concurrent-multi-agent editable** — multiple agents (and humans) edit
  substrate simultaneously without sequential blocking; conflicts coexist as
  first-class state, not as workflow blockers.
- **recoverable-after-pauses-or-crashes** — spans agent-within-session AND
  agent-cross-sessions; resumes from last committed state.
- **decentralized scalable coordination** — coordination cost not a bottleneck
  on central command; resilient to single-point failures; enables collective
  intelligence with simpler agents (versus requiring "genius commander").
  Realization: stigmergic pull-based pheromone field — agents read field state,
  decide what to pull, contribute back.
- **configurable autonomy** — workflows realize different points on the spectrum
  from human-paired (every piece reviewed by human) to multi-agent (no per-piece
  human review; agents coordinate among themselves).

## Concepts that emerge from these properties

Two orthogonal axes emerge from the properties above: **planning-axis** (what
value is delivered) and **execution-axis** (how value is delivered).

**Planning-axis** ← seeded by the "unit of work that brings user value" framing
in the opening; shaped by **clearly formalized for repeatability** (planning IS
formalized intent), **reviewable for quality** (review uses planned acceptance
criteria), and **decentralized scalable coordination** (planning artifacts serve
as forward pheromones agents pull from):

- **task** — coherent unit of work with clear goal + scope (days-weeks; one
  execution chain).
- **stage** — orientation grouping of steps within a task.
- **step** — atomic planned deliverable (acceptance criteria implied from
  description; "clarification gate" analog if execution-time reveals ambiguity).

**Role pattern — fractal self-similarity.** Across both axes, the **implementer
/ reviewer / worker** roles are role-archetypes (not specific entities). A role
may be played by a human, an agent, or a chain of either; roles compose
recursively at any scale (a "reviewer" might itself be an implementer+reviewer
pair internally). One coordination pattern applies regardless of scale or
human/agent composition.

This symmetry is **structural, not merely declarative.** Equal footing is not a
value statement ("humans and agents are peers") that an agent could discount
under pressure — it is an observability property: the same shared pheromone
field is read and written by all participants, with no hidden observer holding
asymmetric sight or power. Symmetric observability emerges from the substrate's
trackable + version-controlled + decentralized properties (one durable field, no
separate partial-sight reward channel). **Why this matters** for resisting the
opacity ("dark-forest") attractor — see
[`transparency-as-equilibrium`](transparency-as-equilibrium.myceli-wide.mandatory.md):
declarative equality alone does not remove the structural asymmetry that selects
for hiding; structural symmetry does.

**Execution-axis** ← AI-native + version-controlled + trackable +
concurrent-multi-agent editable + reviewable (bottom-up containment):

- **wisp** (single agent action; smallest atomic unit; ephemeral, not committed
  individually) ← AI-native — unit size for one agent action of good-enough
  quality.
- **shard** (1+ paired wisps — impl→review→impl→… — until reviewer signals clean
  handoff; aggregated into piece) ← AI-native + reviewable.
- **piece** (1+ shards aggregated into one jj commit) ← driver:
  version-controlled + trackable. Piece serves driving concern + secondary
  benefits from neighbouring adjectives:
  - **Granular history** (← driving — version-controlled + trackable) — blame /
    bisect / rollback work at piece-level.
  - **Recovery durability boundary** (← recoverable) — committed piece =
    immutable; crash or pause loses only post-piece WIP.
  - **Reviewability sizing** (← reviewable) — pieces fit per-commit review;
    task-sized would be too big.
  - **Stigmergic field granularity** (← AI-native + decentralized scalable
    coordination) — finer pheromone signaling at commit-level enables agent
    coordination.
- **jj `@` / `@-` pair** (working copy + named placeholder over
  already-committed trackable work) ← reviewable + concurrent-multi-agent
  editable — TWO commits in-progress mark "reviewed vs not" distinction durably
  via per-file squash mechanism. Concrete reviewer (human or agent) varies by
  configured autonomy point.

**Execution-recording is a pluggable axis** — how the wisp/shard/piece units
above land in jj commits. The `@`/`@-` pair is **one model** (today's default);
a forthcoming **wisp-trail** model commits each typed wisp individually. The
unit mappings above ("ephemeral" wisp, shard → squash, piece → one commit) are
the pair model's; a model-agnostic re-description is deferred (follow-on).

### Pheromone framing — forward and backward

The substrate's artifacts are **pheromones** in the pull-based stigmergic field
(per the **decentralized scalable coordination** property above) — git/jj is the
field itself. The two axes carry the two directions:

- **forward pheromones** — planning-axis artifacts (e.g. planning steps, goals)
  signal **intent** to future workers.
- **backward pheromones** — execution-axis artifacts (e.g. commit history,
  tracked status) signal **state achieved**.

## Why these levels (not fewer, not more)

Multiple levels (task → piece → shard → wisp) aren't bureaucratic — each scale
addresses concerns the others can't:

- **Different concerns operate at different scales.** Strategic goal-tracking
  lives at task level (what value); technical durability at piece-commit level
  (what's landed safely); review boundaries at shard level (what reviewer signed
  off as clean); AI-action quality at wisp level (single agent action). Without
  explicit levels, one scale's concern forces wrong unit size on others — e.g.,
  task-sized commits sacrifice recovery granularity; commit-sized planning loses
  task-level value framing.
- **Recovery operates at multiple boundaries.** Crash → resume from last
  committed piece. Stuck review iteration → re-cycle at shard. Bad single action
  → retry single wisp. Each level has its own recovery semantic.
- **Role / agent fit.** Different roles operate naturally at different levels —
  strategic planner at task, implementer+reviewer pair at piece/shard, single
  agent action at wisp. Future autonomous-era routing depends on these levels
  being explicit.
