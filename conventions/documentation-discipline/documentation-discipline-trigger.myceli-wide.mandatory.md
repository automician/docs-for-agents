---
status: active
created: 2026-05-11
type: convention
obligation: mandatory
activation: unconditional
scope: myceli-wide
---

# Documentation discipline (trigger)

> Thin active rule. Full convention reference:
> [`documentation-discipline-reference.myceli-wide.mandatory.md`](documentation-discipline-reference.myceli-wide.mandatory.md).

## When to consult full reference

Read the full reference BEFORE:

- **Scoping, planning, or drafting changes for a task whose work touches
  agent-loaded artifacts** — read upfront (before drafting PLAN.md, breaking
  work into steps, proposing structural changes, or **drafting concrete wording
  — even in talk-mode, before the first `Edit`**), so conventions shape the
  proposal itself, not just the final edit. **Proposing the wording _is_ doing
  the work** — drafting under a convention you haven't loaded is the trap.
- Creating or modifying any agent-loaded artifact (rules under `.claude/rules/`,
  conventions, constitution articles, coordination docs, CLAUDE.md files).
- Modifying anything under `core/*` or `workers/*` (covers new files + edits).
- Working on tasks that touch myceli infra/architecture (new rules/conventions,
  agent-loaded artifact slot changes).
- **Calibrating load-depth to your role-context** — implementer / reviewer /
  human load different tiers; reference § `Tier-by-role applicability` has the
  table. (Normal-flow implementers rarely need beyond these triggers; reviewers
  and artifact-editors do.)

**Also read [`core/_NAMING.md`](../../_NAMING.md)** when creating a new file
under `core/*` — filename suffix and frontmatter are two halves of one
declaration; pattern-matching only filename from existing examples (without
adding matching frontmatter) is incomplete.

## Key constraints (always-applicable)

- **AI-native readability primary** — optimize for pattern-matching, recall,
  disambiguity (operational instance of
  [`ai-native-partnership`](../../constitution/ai-native-partnership.myceli-wide.mandatory.md)
  § `AI-native as design criterion` — agents are the closer consumers of
  agent-loaded artifacts; meta-in-HTML-comments returns balance to humans for
  meta surfaces).
- **English** for agent-loaded artifacts — technical instructions parse more
  reliably; concept-terms get a canonical English alias.
- **Lean & terse** — every load costs latency/tokens/attention; phrase
  principles compactly (short evocative phrases > verbose explanations).
- **KISS + DRY** — both matter; KISS may trump DRY (favoring readability/
  simplicity) when logical correctness and disambiguity are preserved.
- **SSOT** — declare once, reference elsewhere (within-doc + cross-doc); the
  concrete pattern when DRY applies.
- **Content-type-driven form** — algorithm → numbered steps; state machine →
  table; principle → prose + Why; cross-ref → `` § `Section name` `` (named),
  `§<ID>` (ID handle), or bold lead-in handle-first.
- **Meta-content in HTML comments** — `<!-- ... -->` stripped from walk-up;
  visible via Read tool.
- **Read before edit / partial access** — **always read the target file fully
  before editing**; non-negotiable for `core/` + agent-loaded artifacts (too big
  → split it, don't skimp). Orientation read (frontmatter + intro + full heading
  scan + a grep of the greppable refs — markdown links + `§`, not bold lead-ins)
  is a narrow fallback — editing a large non-governed file, or reading a
  peripheral concept by reference (depth = the reference's granularity; unsure
  if peripheral → treat as central) — see **Orientation read** (reference §
  `Size-economy heuristics`).

For specifics — Read the full reference.
