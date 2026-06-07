---
status: active
created: 2026-05-11
type: convention
obligation: mandatory
activation: inert
scope: myceli-wide
---

# Documentation discipline (full reference)

> Read on-demand when the trigger directs (see
> [`documentation-discipline-trigger.myceli-wide.mandatory.md`](documentation-discipline-trigger.myceli-wide.mandatory.md)).
> Style framework for **agent-loaded artifacts** in myceli — rules under
> `.claude/rules/`, conventions, constitution articles, coordination docs,
> CLAUDE.md files. Content discipline (this convention); orthogonal to syntax
> discipline (a separate concern — markdown formatting).

## AI-native readability primary

> Operational instance of
> [`ai-native-partnership`](../../constitution/ai-native-partnership.myceli-wide.mandatory.md)
> § `AI-native as design criterion` — agent-loaded artifacts are precisely where
> AI is the closer consumer. Meta-in-HTML-comments returns balance to humans for
> meta surfaces (see § `Meta-content lives in HTML comments` below).

Agent-loaded artifacts are read first by AI agents during session walk-up. Style
optimizes for:

- **Agent pattern-matching** — short, evocative phrases encode patterns
  efficiently for in-context recall.
- **Recall under context pressure** — agents load many artifacts at session
  start; each token costs latency + attention budget.
- **Disambiguity** — agent shouldn't have to choose between conflicting
  interpretations.

Humans reading the artifact benefit from terse content too. Where human
comprehension needs more — use § `Meta-content lives in HTML comments`.

**Docs ≠ conversation register.** This disambiguity lean governs agent-loaded
artifacts, not human↔agent talk. A term may be precise here yet stay loose in
chat (the human holds live context + clarifies on the fly) — the registers
needn't align. Disambiguate where the agent would otherwise resolve by context;
don't chase zero term-overlap (KISS), and don't push doc-precision back into
conversation.

## English-language

Agent-loaded artifacts are written in English — technical instructions parse
more reliably, and model training is overwhelmingly English-grounded for
technical concepts. Project-specific concept-terms get a canonical English
alias; conversational content may stay in a contributor's native language.

## Lean by default

Every agent-loaded artifact loads every time someone works in its scope. Verbose
content costs latency, tokens, and attention budget on every read. Prefer the
lean version. Add context only if it materially changes **how to apply** the
rule — rare.

## Terse principle phrasing

Short, evocative phrases capture patterns; agent pattern-matches on the phrase
plus minimal surrounding context. Compresses pattern density per token.

Examples from existing myceli rules: "fractal-self-similarity", "clean-handoff
gate", "log-with-work principle", "pull-based stigmergic coordination",
"format-on-handover principle".

Trade-off: terse phrasing may opacify for first-time human readers. Mitigate via
HTML-comment elaboration. The phrase remains the canonical handle; the comment
carries the verbose explanation for humans.

## Content-type-driven form

> Sibling §-level to § `Terse principle phrasing` + §
> `AI-native readability primary`. Both upstream principles point at the same
> trade-off — when content is naturally algorithmic, naturally structured, prose
> adds ambiguity and verbosity. Choose form that fits the content type.

| Content type                         | Preferred form                                                                                               |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| Algorithm / procedure                | Numbered steps with explicit verb-noun action; conditionals `if X: ...; else: ...` inline                    |
| State machine / state classification | Table (rows = states, columns = variables + action)                                                          |
| Decision tree                        | Nested bullets or ASCII tree                                                                                 |
| Principle / concept                  | Prose paragraph + Why-line (see § `Principles state their Why`)                                              |
| Cross-reference                      | Backtick section names; `§<ID>` for ID handles; bold lead-in handle-first (see § `Cross-reference notation`) |

**Why:** algorithmic content forced into prose introduces ambiguity (where does
each step start? where does the conditional branch end? what's the loop?).
Structured forms communicate the same information with less reader overhead —
reader's shape-parser kicks in directly. Same payoff as syntax-highlighting in
code.

**Why not "always pseudocode"** (cf. SudoLang and similar): forcing all content
into a programming-like syntax negates the reasoning value of natural language
for principles + concepts. Content-type-driven form is **selective** —
algorithms get algorithmic form; principles stay prose. The selection is the
rule.

**Examples that already work in myceli:**

- `workflow-piece.md` Steps 1-9 — numbered procedure with verb-noun actions.
- `workflow-piece.md` § `Recovery state table` — state classification matrix.
- This convention's § `Meta-content lives in HTML comments` ("Goes / Stays /
  Alternative places" bullets) — decision-tree-ish; reader scans each axis.

**Anti-pattern:** state machine described as prose paragraph — reader has to
mentally reconstruct the state-variable matrix from sentences. Or: algorithm
buried in prose without verb-noun shape — reader parses each step's intent
twice.

### Cross-reference notation

Backtick section names; cite bold lead-in handles handle-first.

- **Named section** (within-doc or cross-doc): `` § `Section name` `` — e.g.,
  ``see § `Recovery state table` for details``.
- **Cross-doc:** prefix the **file** — a repo-relative path
  (`` `core/conventions/foo.md` § `Section name` ``), a markdown link, or an
  unambiguous short name (`workflow-piece`, `cc-mechanics`; a doc may use its
  own short name, e.g. `reference` for this one). The same `file` token appears
  in the bold-lead-in form below.
- **ID handle** (any section level — a number or other space-free token):
  `§<ID>`, no backticks; the token self-bounds. E.g. `architecture.md §3.1`,
  `decisions-log.md §12`.
- **Bold lead-in handle** (see § `SSOT`): cite **handle-first** —
  ``**Name** (file § `Section`)``; the handle is the reference's focus,
  `(file § X)` just the locator. Within-doc, drop the file:
  ``**Name** (§ `Section`)``. Handle nearby / obvious, drop the locator and use
  it inline — e.g. "run the **Parked-piece check**".

**Discoverability — grep-derived, not indexed.** Don't maintain a
`## Cross-refs` section that re-lists every ref — it duplicates the doc and
drifts (a hand-written TOC, one axis over). A ref's **home encodes its role**:
inline = load-bearing (cited at the point of dependency); the visible
`Connected` section = lineage (+ a one-line "why related" gloss); a bare
concept-term = ambient vocabulary (used freely, no cite). Recover the inventory
on demand by grep — markdown links + `§` refs grep cleanly; the fuzzy kinds
(bold lead-ins ≡ plain bold, backtick-handles ≡ code spans) are the
`fix-cross-refs` tool's job. orient-read leans on the clean subset (intro +
`Connected`); audit-grade completeness is `fix-cross-refs`.

## Principles state their Why

Constitution articles and conventions embed explicit reasoning inline —
typically a **Why** section (rationale) plus a **How to apply** line (when/where
it kicks in). Visible across the constitution and convention articles here.

Why — two reasons:

- **External evidence:** Anthropic's "Teaching Claude Why" study (2026-05) —
  training on principles-with-reasoning generalizes ~7× better than aligned
  demonstrations alone. At training-time; applying it to in-context agent-loaded
  artifacts is an extrapolation, not yet empirically verified.
- **The mechanism:** pairing a rule with its rationale lets an agent
  pattern-match both — judgement in edge cases instead of mechanical following.

For new constitution articles / conventions — follow the pattern. For edits
adding rule body — include Why when the rule's edge-case behaviour depends on
it.

### When to inline Why in a step vs extract into separate § Principle

**Default: inline**, as close to the rule application as possible. Reader
encounters Why next to What — no scrolling, no scanning.

**Extract into separate § Principle** when:

- The Why is referenced by **multiple** sections within the doc AND
- The cited sections are **far enough apart** that reader would scroll between
  them OR
- The Why is **likely to evolve** (the principle is still being shaped) — a
  named § is a stable handle even as the body shifts.

Rule-of-three from code (extract on 3rd occurrence) is a **starting point**, not
a strict trigger. Distance matters: 2 occurrences within the same section —
inline both, no extraction needed. 2 occurrences ~100 lines apart — extract
already, even at count 2, because drift risk is real (edit one, forget the
other; even an agent might miss a far-away copy on grep).

**Heuristic — ask:**

1. Will I (or another agent / worker) edit one occurrence and remember to
   propagate to all others? If "no" — extract.
2. Can a reader hold all occurrences in their head at once (visible together
   without scrolling)? If "yes" — inline; if "no" — extract.
3. Is the Why itself still evolving (the principle being shaped)? If "yes" —
   extract early, even at occurrence count 2.

**Anti-pattern:** premature extraction of a Why that appears only once — adds
indirection cost without payoff. Inline-too-eagerly is cheap to fix (extract
later when the 2nd occurrence appears); extract-too-eagerly creates dangling
named handles + reader navigation tax.

## KISS and DRY both matter

Both principles important; sometimes tension. **KISS may trump DRY (favoring
readability/simplicity) when logical correctness and disambiguity are
preserved.** Reverse holds when duplication risks drift between copies over
time.

Heuristics:

- Three similar lines often beat a premature abstraction (KISS).
- Two definitions of one rule drifting apart is worse than a slightly awkward
  shared reference (DRY).
- When in doubt — pick the option that minimizes ambiguity for the agent reader.
  Both KISS and DRY serve that goal.

## SSOT — declare once, reference elsewhere

Two flavors of single-source-of-truth in agent-loaded artifacts:

- **Within-doc SSOT** — when a principle, procedure, or concept appears in
  multiple sections of the same artifact, declare it once at a named handle
  ("function definition") + reference by handle elsewhere ("function call").
  Avoids prose drift between sections.
- **Cross-doc SSOT** — when downstream artifact would otherwise restate
  upstream's body, reference upstream's handle instead. Avoids re-statement
  drift between artifacts. "Continue on top of upstream, don't restate it."

**What counts as a referenceable definition** — the named **handle** you cite
instead of re-stating. Two forms in markdown:

- **`§` heading** (any level) — names the section beneath it.
- **bold lead-in** — a bold phrase that names the content it opens: a list item,
  a paragraph, or a paragraph introducing a sub-list / table (e.g.
  **Parked-piece check**, **Clean shard handoff**).

Once a thing is named, **reference the name** (`per § X`; "run the
**Parked-piece check**") — don't paraphrase its body at the call site.

**How to cite each** (notation → § `Cross-reference notation`): a `§` heading,
cite the section — workflow-piece § `Session start (cold)`; a **bold lead-in**,
cite handle-first — **Parked-piece check** (workflow-piece §
`Session start (cold)`).

**Paraphrase is the insidious flavor of drift.** A _slight rephrase_ (not a
verbatim copy) reads as fresh prose, so it evades notice — yet it silently
duplicates the definition, and the copies diverge over edits. (Verbatim
duplication at least greps as identical; paraphrase doesn't.) Compounds at scale
and toward autonomy: agents learn the near-duplicates and propagate the drift.

**Why:** DRY in docs has the same payoff as DRY in code — single point of edit,
no drift, less reading load. Inline duplication asks the reader (human or agent)
to verify the copies stay consistent — a cost paid on every read.

**Programming analogy** (pairs with future code-discipline; same root
principle):

- Cross-doc SSOT ≈ **module import + composition**. Downstream module imports
  `foo` from upstream; consumes as-is or wraps. Never redefines `foo`'s body.
- Within-doc SSOT ≈ **function call vs inlined code**. Single body definition,
  multiple call sites. No drift risk.

**Anti-patterns:**

- A `## Principle` section restates the Why already inlined in the procedural
  step that triggers it → Why belongs once, in the step (see also §
  `Principles state their Why` → §
  `When to inline Why in a step vs extract into separate § Principle`).
- Session-wrap variants 1 & 2 restate per-piece iteration steps verbatim →
  reference Steps 4-9 by handle, don't recopy body.
- "Ritual" section duplicates per-piece iteration steps → either reduce the
  ritual to terse algorithmic block referencing Steps, or consolidate steps to
  reference ritual; not both.
- `workflow-piece.md` § `Session start (cold)` restates the onboarding trigger's
  - walk-up mechanics (cross-doc) AND restates auto-walk facts already in same
    file (within-doc) → reference both by handle, don't restate body.
- A call site **paraphrases** a named definition instead of citing it — the
  rephrase reads original but is a silent copy that drifts. (Live model:
  workflow-piece § `Recovery state table` signal-1 cites the **Parked-piece
  check** rather than re-describing it.)

**Distinction from neighboring patterns:**

- § `KISS and DRY both matter` (above) names the trade-off space; SSOT is one
  concrete pattern within the DRY side. KISS may still trump if a single
  reference would obscure the procedure for readers (rare; usually a sign that
  the reference is in the wrong place).
- § `Progressive disclosure` (below) is an **orthogonal** mechanism for
  **runtime-loading cost** (not DRY semantics). May pair with SSOT (a thin
  walk-up rule references an inert reference) but solves a different concern.

## Meta-content lives in HTML comments

> Mechanism: block-level HTML comments stripped from walk-up; surfaced via Read
> tool. See
> [`cc-mechanics.task-wide.optional.md`](../../coordination/cc-mechanics.task-wide.optional.md)
> § `HTML comment handling`.

**Goes in HTML comments:**

- **Provenance** — when a principle was added, who proposed it, prior rule it
  refines or replaces.
- **Cross-refs to large foundational docs** (e.g., `architecture.md §N.M` as
  breadcrumbs — useful map, costly to auto-load).
- **Revision history** — "added 2026-05-08 after empirical issue with X".
- **Anti-pattern dates** ("Anti-pattern (caught 2026-05-10)").
- **Trigger-to-revisit** — when the rule should be re-evaluated.
- **Verbose human-friendly elaboration** of terse main-body phrases — when the
  lean agent-optimized version would lose clarity for human maintainers.

**Stays in main body (agent-visible):**

- The rule / principle / constraint itself.
- Concrete actionable guidance.
- Examples that disambiguate the rule.
- Mandatory cross-refs the rule actively depends on — cited **inline in body**
  at the point of dependency, so walk-up reads them in context.

**Alternative places** (when meta doesn't belong in-file at all):

- Commit message — for revision-specific provenance tied to the change.
- A central decision log — for architectural rationale that spans multiple
  files.
- Changelog — for user-facing release notes.
- PLAN.md — for task-specific context that informs the rule but doesn't belong
  with it.

## Progressive disclosure

Decompose an artifact's content into tiers by how often an agent needs to load
it (load-cost-vs-need). Two orthogonal axes shape the result, plus one
cross-cutting property:

- **Tier-pattern** — how many tiers (by depth-of-need profile). See §
  `Tier-patterns`.
- **Tier-mechanism** — which CC primitive holds each tier. See §
  `Tier-mechanisms`.
- **Thin-layer gating** — how an always-on thin layer triggers the deeper load.
  A cross-cutting property (defined only for multi-tier patterns; partly
  constrained by the chosen mechanism), not a third axis. See §
  `Thin-layer gating`.

### Tier-patterns

How many tiers — choose by content's depth-of-need profile.

| Pattern    | When to use                                                                                         |
| ---------- | --------------------------------------------------------------------------------------------------- |
| **1-tier** | Whole convention fits one always-loaded artifact; small enough to load every session.               |
| **2-tier** | Always-applicable essence + occasional deep details: thin always-on layer + on-demand deeper layer. |
| **3-tier** | Always-on essence + relevance-conditional operational depth + explicit-only deep details.           |

### Tier-mechanisms

Which CC primitive holds a tier. Mechanisms **compose** to realize a pattern — a
2-tier split is typically a thin walk-up rule + an inert reference, or a single
skill (which spans two tiers by itself).

| Mechanism                                                | Realizes                                                            | Load behavior                                                                                                                                             |
| -------------------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Walk-up artifact** (CLAUDE.md, `.claude/rules/<x>.md`) | Tier-1 (always-on)                                                  | Loaded every session via walk-up; HTML comments stripped.                                                                                                 |
| **Inert reference** (`.md`, Read on-demand)              | A deeper tier (Tier-2 / Tier-3)                                     | Read explicitly when directed; HTML preserved.                                                                                                            |
| **Skill** (`SKILL.md`)                                   | Tier-1 (frontmatter descriptor) **+** Tier-2 (body), one artifact   | Frontmatter visible in listing at session start; body loads on description-match relevance or explicit `/invoke`, then persists. See § `Skill mechanism`. |
| **Subagent** (Agent tool, `.claude/agents/<name>.md`)    | Mid/deep depth (Tier-2 + selectively Tier-3), **off** parent budget | Fresh isolated window; parent pays invocation + summarized return, not the depth-load. See § `Subagent mechanism`.                                        |

### Thin-layer gating

How a thin always-on layer triggers the deeper load. Three gate types — flavor
name + precise gloss:

- **Imperative** (outcome-gated). Thin layer is a standing directive: "at moment
  X, do Y; if Y's outcome meets condition Z, load `<ref>` and follow it". The
  deeper load is gated by the _outcome_ of running the directive, not by topical
  relevance. Examples: the onboarding trigger → the onboarding flow; this
  convention's `documentation-discipline-trigger.md` → this reference.
- **Hint** (ambiguity-gated). Thin layer is guidance + fall-back: "handle
  ambiguous X by common-sense Y; for specific cases see `<ref>`". Agent uses
  human-like logic for usual cases; loads the reference only on _residual
  ambiguity_; if still ambiguous after reading it, escalates per the active mode
  (in `tight-collab` — asks the human reviewer).
- **Relevance-gated** (skill-native). Thin layer is a relevance descriptor
  (`description` + `when_to_use`); CC matches it against the task and loads the
  body on topical match. The skill mechanism's native gate.

**Thin-rule vs skill — when to use which.** This sharpens the gate list above:
imperative + hint typically ride a thin walk-up rule, while relevance-gated is
skill-native — because the thin layer _is_ a different thing in each. An
imperative/hint thin-rule is an **active directive** the agent runs every
session at moment X (outcome / residual-ambiguity gates the load); a skill's
descriptor is **passive** — CC matches it on topical fit. Pick a thin-rule (not
a skill) when the always-on layer must _do_ something every session — not merely
advertise relevance — **or** when the directive is too rich for the plaintext
frontmatter cap (see § `Skill mechanism`).

**Gate cross-cuts mechanism.** A hint or imperative gate _can_ be skill-hosted
if the directive/guidance fits the frontmatter cap (plaintext, ≤1536 chars) —
the gates are not unique to the walk-up-rule + inert-reference combination.

**All gates:** the thin layer auto-loads (walk-up rule → HTML stripped; skill
frontmatter → always in listing); the deeper layer loads on-demand (inert
reference via Read → HTML preserved; skill body on invocation → HTML _not_
stripped, see § `Skill mechanism`).

### Skill mechanism

> Realizes Tier-1 (frontmatter descriptor) + Tier-2 (body) in one artifact (see
> § `Tier-mechanisms`); native gate is relevance (see § `Thin-layer gating`).

**Constraints on skill viability:**

- **Frontmatter cap:** `description` + `when_to_use` combined ≤1536 chars
  (overflow drops least-used skills first per docs).
- **Plaintext only** in frontmatter — no markdown structure, no examples, no
  inline code. Suitable for "what + when" pointer, not rich directive.
- **Body HTML NOT stripped** (Read-tool-like loading) — recurring token cost for
  every comment, every post-invocation turn. Meta belongs in sibling files, NOT
  body HTML comments.
- **Body persists** across all post-invocation turns within session — lean body
  imperative.

### Subagent mechanism

> Off-budget mid/deep depth (Tier-2 + selectively Tier-3) in a fresh isolated
> window — see § `Tier-mechanisms`. Parent pays invocation + the subagent's
> summarized return, not the depth-load.

**When to use:** a bounded sub-task needs discipline-depth that would blow
main-session budget if loaded inline — e.g. a review pass checking work against
the full reference. The subagent holds the depth ephemerally and returns a
summary.

**Constraints:**

- **Summarize the return** — a subagent dumping raw output back negates the
  saving (cf. CC's Explore returns findings, not raw files).
- **Don't over-fragment** — splitting one task across many specialist subagents
  dilutes the core benefit (context preservation); each invocation has fixed
  overhead.
- The full reference is **not** auto-loaded into the subagent — instruct an
  explicit Read. (What _is_ auto-loaded — the CLAUDE.md + `.claude/rules/`
  walk-up, in a fresh isolated window — see
  [`cc-mechanics.task-wide.optional.md`](../../coordination/cc-mechanics.task-wide.optional.md)
  § `Subagent context loading`.)

### Size-economy heuristics

Without discipline, tiers accumulate bloat — defeats cost-saving benefit of
tiering.

**File-size thresholds — per tier.** Different tiers pay different per-load
costs; thresholds scale accordingly. When file exceeds threshold,
**split-when-exceeded**: extract growing section into sibling file (next tier
down), reference from parent.

| Tier                                                 | Threshold (target)      | Rationale                                                                                                                                                                                                         |
| ---------------------------------------------------- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tier-1 (walk-up artifact — rule / CLAUDE.md section) | **~75 lines**           | Loaded every session in every cwd, and many stack — so the unit is one rule or one CLAUDE.md section, not the whole file. Most myceli rules land ~50; coordination-substrate is a constitutional-level exception. |
| Tier-2 (skill body)                                  | **~300 lines**          | Loaded only on invocation, but persists across all post-invocation turns. Skills page suggests under 500; myceli leans tighter.                                                                                   |
| Tier-3 (inert reference / skill-sibling files)       | **~500 lines per file** | Read on explicit need only — once per Read call, it does not persist if not Read again. Prefer multiple smaller siblings over one big file.                                                                       |

**Unit per tier:** Tier-1's unit is a single rule or CLAUDE.md _section_ —
CLAUDE.md aggregates many sections, so the whole file isn't the unit; Tier-2's
is the skill body; Tier-3's is each sibling file. The subagent mechanism (a
runtime window, not a file) has no line threshold — it lives in §
`Tier-mechanisms`, not here. The Tier-1 ~75 is a **working hypothesis** pending
a calibration baseline.

**Compact mechanic for prior-versions / change-history sections:** append-
newest-first with age-summarize:

- Recent N entries (3-5) — verbatim with date + brief context.
- Entries older than N — summarized into 1-line aggregates ("2026-04: 5
  refinements landed").
- Cumulative history >6 months OR aggregate-summary >5 lines — extract to
  separate `history` sibling file, leave one-line pointer.

**Anti-pattern:** keeping all prior-version entries verbatim forever in main
body — turns lean reference into ever-growing log.

**Why a budget anchor (not just per-file cost):** per-tier thresholds serve a
**session-level cumulative** budget, not only per-file load — cumulative
walked-up + task-dependency content competes against a safe budget well below
the model's ceiling (see
[`cc-mechanics.task-wide.optional.md`](../../coordination/cc-mechanics.task-wide.optional.md)
§ `Context budget + session resume`). Tier-3 ballast auto-loaded everywhere
would erode the margin fast — hence on-demand, tiered, lean.

**Edit-safety axis (not just load-cost):** small, fully-readable files also
prevent partial-read bugs. **Always read a file completely before editing it** —
partial reads miss late-file context and Edit fails silently on stale partial
context. **Non-negotiable for any agent-loaded artifact or anything under
`core/`**: too large to read fully → split it (above), never skimp the read.
Size-economy serves two axes: cumulative load-cost AND edit-safety.

**Orientation read (narrow fallback).** The cheap **skeleton** of a file —
frontmatter (`status` / `type` / `scope` / `activation`) + intro blockquote
(purpose + upstream cross-refs) + a scan of **all** headings (full TOC /
structural map, incl. a `Connected` section where present) — recovers identity /
scope / where-things-live + where-it-connects without the body (Read caps ~2000
lines/call, so a big file can't be read in one pass anyway). Where-it-connects
is **grep-derived, not index-maintained**: the intro gives the load-bearing
upstream refs, the heading-scan flags the `Connected` section, and **a grep of
the greppable refs** — markdown links + `§` refs (not bold lead-ins, which don't
grep cleanly) — completes the inventory. No hand-maintained `## Cross-refs`
index, the same way the heading-scan needs no hand-written TOC; which refs
grep + why no index — see **Discoverability**, § `Cross-reference notation`.
**Never a shortcut around the Edit-safety rule** when editing a governed file
(`core/` + agent-loaded — those are read fully, always). Permitted in two cases:

- **Editing** a large file that is neither under `core/` nor an agent-loaded
  artifact (e.g. a large un-split decision log) — the sanctioned fallback until
  it's split.
- **Reading a _peripheral_ concept by reference** — a section reached via a
  cross-ref (or **bold lead-in**) that explains a side concept, not the one
  under task action. Enough **even for a `core/` / agent-loaded target** here:
  the load-bearing rules are already walked-up in context, and the reference's
  own granularity is the depth signal — a section / bold-lead ref says "this
  part suffices", a whole-file ref says "read it all". The concept under task
  action is read **fully regardless of file size**; unsure whether a concept is
  peripheral → treat it as central.

A workaround, not a substitute — the fix is still to split toward
full-readability.

### Preconditions: when tier-split helps vs adds overhead

Tier-split delivers context savings **iff** the trigger fires **selectively**,
not in ~all sessions:

- ✓ **Onboarding-trigger** — thin rule always loaded; full reference (the
  onboarding flow) loads only when profile absent (rare — typically only the
  first onboarding session). Most sessions skip the reference content load
  entirely. Clear save.
- ✓ **Documentation-discipline-trigger** (companion to this reference) — fires
  selectively (only when touching agent-loaded artifacts or scoping a task that
  will). Most session-time doesn't fire it. Clear save.
- ✗ **Universally-firing conventions** (e.g., per-piece workflow in myceli,
  fires in ~every task-work session) — split adds bifurcation overhead without
  compensating savings. **Anti-pattern: splitting a near-universally firing
  convention.** Same goal (context reduction) addressed via leaning the body
  within a single file (terser phrasing, meta-in-HTML comments, DRY
  consolidation).

**Empirical check before splitting:** how often does the trigger condition fire
across recent N sessions? Selective firing → split candidate. Near-universal
firing → lean-in-place candidate.

**3-tier specific consideration:** Tier 1 walk-up rule must stay
near-universally-relevant (else it bloats every session); Tier 2 skill must have
description-match relevance reliably for benefit to materialize; Tier 3 must be
genuinely explicit-only (rarely needed in normal flow) — if it turns out
frequently needed, it belongs in Tier 2, not Tier 3. If any of the three fails —
fall back to 2-tier.

### Tier-by-role applicability

Preconditions (the preceding §) decide **whether** to tier; this decides **who
loads which tier**, given the structure. The tier a worker loads tracks its
role, not just the content:

| Role              | Loads                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------- |
| Agent implementer | Tier-1 thin rules always; mid-tier reference only for the most complex tasks; never Tier-3. |
| Agent reviewer    | Tier-1 + at least mid-tier reference (review needs depth); Tier-3 rarely (ballast).         |
| Human             | On-demand for navigation / maintenance; meta surfaces (HTML comments) are human-facing.     |

**Exception (any row):** a worker loads whatever tier holds the content it is
_directly working on_ — editing or reviewing Tier-3 content means loading it,
regardless of the role's normal ceiling.

**Candidate mechanism:** a thin always-loaded trigger can tag Tier-3 sibling
paths "reviewer-only / deep-troubleshooting-only", so role-context drives the
on-demand load rather than a blanket default. Pairs with § `Subagent mechanism`
— the reviewer's depth-load can run in a subagent's window, off the
implementer's budget.
