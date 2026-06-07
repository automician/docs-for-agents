---
status: active
created: 2026-04-30
type: meta # file-naming convention + vocabulary
obligation: n-a
activation: inert
scope: none
---

# File-naming convention + vocabulary for `core/`

This doc describes (a) the **vocabulary** for classifying `core/*` files along
Obligation × Activation × Scope (+ orthogonal `type:`), and (b) how **Scope +
Obligation** are encoded in dir/filename so they're visible from `ls` without
opening files. Activation stays in frontmatter only (less commonly scanned by
humans).

> **About this file.** This is Myceli's _own_ naming convention for its `core/`
> tree, shipped as a concrete example of the orient-at-`ls`-time idea.
> Structural paths below (`core/`, `towns/`, the registries) refer to the full
> Myceli substrate — here you are looking at the convention itself, not a
> complete tree.

## Vocabulary

### Obligation

- `mandatory` — consumer must see this content (load it as rule or reference
  it).
- `optional` — consumer may opt in by symlinking from
  `<consumer>/.claude/rules/`.
- `n-a` — file is meta (`_*` prefix files: `_README.md`, `_SYMLINKS.md`,
  `_REGISTRY.md`, `_slot.md`, `_NAMING.md`); not consumed as rule by CC. Meta
  files **don't** carry `.n-a.md` suffix — prefix already signals meta status.

### Activation

- `unconditional` — loaded at session start via walk-up `.claude/rules/` (works
  through symlinks).
- `path-scoped` — loaded on Read of a file matching the `paths:` glob in
  frontmatter.
- `discovery` — CC's native skill registration via `.claude/skills/` (filename
  pattern `SKILL.md`).
- `inert` — not loaded; reference doc only.

### Scope (at which consumer level the file is mandatory)

- `myceli-wide` — every session inside myceli (every town, every task, every cwd
  within the repo).
- `town-wide` — every session inside a specific town (each town opts in by
  symlinking from `towns/<n>/.claude/rules/`).
- `task-wide` — every session inside a specific task (the task opts in by
  symlinking from `<task>/.claude/rules/`).
- `per-role` — loaded whenever a specific role is active (role-driven
  activation; mechanism TBD until roles are wired).
- `per-skill` — loaded whenever a specific skill is active (skill-driven
  activation; mechanism TBD until skills wire rules).
- `per-consumer` — scope is **delegated to whoever consumes it**. The file is
  reusable; any consumer (myceli root, town, task, role, skill) can symlink it
  into its `.claude/rules/`. Use this when the file's scope intentionally varies
  per use-case rather than being fixed. _Difference from per-role / per-skill:_
  those are tied to specific role/skill activation. `per-consumer` is fully open
  — any consumer type can pick it up.
- `none` — file is meta (`_*` prefix). Filename **does not** carry `.none.md`
  suffix.

### `type:` (orthogonal — kind of doc)

Describes what _kind_ of document the file is — **not** how it activates.
Observed values:

- `civic-law` — a foundational principle / constitution article (e.g.,
  `honest-disagreement-over-deference.*`)
- `convention` — codified practice (e.g., `symlink-discipline.*`)
- `external-mechanics / conspectus` — distillation of external-tool docs (e.g.,
  `cc-mechanics.*`)
- `registry` — index/listing (`_REGISTRY.md`)
- `meta` — slot-doc / structure doc (`_README.md`, `_NAMING.md`)

Other `type:` values exist for other content kinds — same purpose: describe
content form / authorship intent.

`type:` is **orthogonal** to Obligation × Activation × Scope. A `convention` may
be mandatory unconditional myceli-wide; or optional path-scoped task-wide —
`type:` doesn't constrain that. Activation is wired via
`<consumer>/.claude/rules/` symlinks; Obligation/Scope are accounting columns in
the registry. `type:` lives independently as content-form metadata for human
navigation. Taxonomy is informal.

## Filename encoding

> **Scope of this convention:** currently `core/*` only; other parts of the
> substrate may adopt it later if they author classifiable content of their own.

**Filename suffix and frontmatter are two halves of one declaration — both
required, must match.** Adding `.<scope>.<obligation>.md` without matching
frontmatter (or vice versa) is incomplete; pattern-matching only the filename
from existing examples is a known trap.

If scope/obligation is **not yet defined** for a file (TBD), neither half
carries it — the absence itself is signal. "No suffix" never means "default
mandatory"; it means "not declared yet".

**Scope** + **Obligation** are encoded in dir/filename (the glance-time half)
AND in frontmatter (the in-file half). **Activation**, **`status`**, **`type`**,
and **`created`** stay in frontmatter only.

### Frontmatter shape (non-meta files with declared scope+obligation)

```yaml
---
status: active # active | slot-stub | living | inert
created: YYYY-MM-DD
type: convention # see § type below for values
obligation: mandatory # must match filename suffix
activation: unconditional # unconditional | path-scoped | discovery | inert
scope: myceli-wide # must match filename suffix
---
```

Meta files (`_*` prefix) are exempt from suffix encoding; frontmatter may carry
`obligation: n-a, scope: none, activation: inert` (or be omitted) — see §
Meta-files exempt from suffix encoding below.

## Forms (writer chooses per file)

### Flat form (suffixes in filename)

```
<name>.<scope>.<obligation>.md
```

Order: scope before obligation. `.md` extension always last (so editors and
tools still recognize markdown).

Examples:

```
symlink-discipline.per-consumer.mandatory.md
cc-mechanics.task-wide.optional.md
task-management.town-wide.mandatory.md
```

### Nested form (subdirs in path)

```
core/<semantic-dir>/<scope>/<obligation>/<name>.md
```

Or partial nesting with one axis as suffix:

```
core/<semantic-dir>/<scope>/<name>.<obligation>.md
core/<semantic-dir>/<obligation>/<name>.<scope>.md
```

Pick **flat** when files within a semantic dir are sparse / one-offs across
scope-axis values; pick **nested** when many files share a scope (so clustering
them in a subdir provides useful `ls scope/` view).

This flexibility is inspired by
[react-router-auto-routes](https://github.com/kenn/react-router-auto-routes)'
flat-vs-nested choice — writer optimizes per case.

## Meta-files exempt from suffix encoding

Files matching the existing `_<name>.md` prefix convention are **meta** — not
consumed as rules by CC, treated as documentation about the slot:

- `_README.md` — slot intro (purpose, distinction guidance, cross-refs)
- `_SYMLINKS.md` — incoming symlinks registry for the slot
- `_REGISTRY.md` — file listing with classification (used at top-level
  `core/_REGISTRY.md`; per-slot rarely needed since top registry covers)
- `_slot.md` — slot-stub placeholder
- `_NAMING.md` — this file (top-level only)

Frontmatter for these may carry
`obligation: n-a, scope: none, activation: inert`, but **filename does not**
carry `.none.n-a.md` suffix because the `_*` prefix already signals meta status.

## How to apply (rollout strategy)

This convention is **incrementally rolled out**, not retroactively imposed:

1. New files — follow the convention once their scope + obligation is defined.
2. Existing files where frontmatter scope + obligation is populated — rename to
   follow the convention atomically (in the same commit as the frontmatter
   update).
3. Existing files with no scope + obligation declared yet — touch them only when
   their classification is actually decided; no en-masse rename.

**Do not** create scope subdirectories preemptively; nest only when ≥3 files
share the same scope and clustering helps.
