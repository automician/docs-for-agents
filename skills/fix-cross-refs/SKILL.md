---
name: fix-cross-refs
description: >
  Audit and fix cross-references (Q-refs, section-refs, changelog-refs) in
  structured markdown documents. Invoke when the user asks to audit references,
  check that links/anchors still point where their labels claim, verify internal
  consistency of a large evolving document, or says things like "audit the refs
  in X.md", "find broken refs", "run a consistency check". The skill detects
  cross-ref patterns across languages, so equivalent phrasings in other
  languages trigger it too (e.g. Ukrainian "перевір посилання в X.md", "знайди
  биті refs"). Also invoke proactively when you notice a broken cross-reference
  while working on another task — apply the algorithm to fix the single ref and
  decide whether to offer a full audit. Especially appropriate after
  reorganizing numbered items (Q1, Q2...) or sections — number shifts commonly
  break references silently.
argument-hint: <target-doc> [--mode=plan|act]
---

# Fix Cross-References

Audit cross-references in a structured markdown document and produce either a
**plan of fixes** (for review) or **direct edits** (for low-risk mechanical
cases). Applies to evolving documents where labels drift out of sync with
anchors after renumbering or reorganization — common in architecture docs,
design specs, research notebooks.

## When to use

Invoke explicitly for tasks like:

- "Audit consistency of cross-references in `architecture.md`"
- "Section numbering shifted — check the refs didn't break"
- "New items were added to the Q-registry; verify old references still resolve"
- "Before committing a reorganized doc, check nothing dangling"

Don't invoke for simple one-ref lookups — use `Read`/`Grep` directly.

### Auto-invocation: when you notice a broken ref mid-task

If you encounter what looks like a broken reference while doing unrelated work,
apply this algorithm to fix that single ref — don't leave the rot. But be
deliberate about scope:

1. **Fix just the one ref** by default. Respect the user's current task — don't
   expand scope silently.
2. **Check for systemic signals** while fixing. Does the break look like part of
   a pattern? Signals:
   - Numbering shift (Q4 mislabeled → likely other Q-refs also shifted)
   - Section reorganization (one `(7.5)` is wrong → maybe others)
   - Naming convention change (one legacy `Q-n3` → maybe more)
3. **Communicate the decision** after fixing:
   - If isolated: "Fixed `<ref>` at line N. Looks isolated, didn't run full
     audit. Say the word if you want the full sweep."
   - If systemic signals: "Fixed `<ref>` at line N. This may be part of a
     broader <pattern> — recommend a full audit. Should I run it now?"

The principle: don't silently let broken refs accumulate, but also don't hijack
the user's flow with an unrequested full audit.

## Inputs

Ask the user (or infer) for:

1. **Target document** — absolute path to the `.md` file to audit.
2. **Reference types to check** — default: all three (Q-refs, section-refs,
   changelog-refs). User may restrict (e.g., "just Q-refs").
3. **Ontology sources** — where the "truth" lives:
   - **Q-registry**: which section holds `<a id="qn"></a>` anchors. Default:
     detect by scanning for the anchor pattern and the registry-style section
     title (English `Open Questions Registry`, Ukrainian
     `Відкриті питання — реєстр`, or equivalent in other languages).
   - **Section structure**: derived from `## N.M.` / `### N.M.N.` headings in
     the target doc itself.
   - **Archive/history**: directory (or specific files) to search when a
     reference appears to be for a topic missing from the current registry.
     Default: ask the user if the doc has historical predecessors.

## Reference types and patterns

**Q-refs** — `[Qn](#qn): <desc>` or similar. Default pattern:
`\[Q\d+\]\(#q\d+\)`. Match against registry entries like
`<a id="qn"></a> **Qn. Topic** ...`.

**Section-refs** — inline numeric references to document sections. Default
patterns:

- `(N.M)` — parenthetical shorthand
- `section N.M`, `see N.M`
- `§N.M`, `§ N.M` — section-sign shorthand

Match against actual `## N.M.` / `### N.M.N.` headings in the target doc.

**Changelog-refs** — references to external history files. Default patterns:

- `session N`, `Part X`

Match against files in the archive/history directory (e.g.,
`session-N-changelog.md`) and against internal structure markers (if the
changelog has labeled parts, check those too).

### Language-specific patterns (configurable per project)

The algorithm is language-neutral; patterns are the only part that needs
localization. When invoked, detect the document language and extend the English
defaults above. Example extension for a Ukrainian/English-mixed document:

- Section-refs: `розділ N`, `розділ N.M`, `див. N.M`, `(див. N.M)`
- Changelog-refs: `сесія N`, `Частина X`

Add equivalents for whatever language the document uses — accept them via input
or infer from the document's text (e.g., German `Kapitel N`, French
`chapitre N`). The core algorithm doesn't care about the surface form — only
that each reference has a pattern that matches its target type.

## Procedure

### Step 1 — Collect inventories

In parallel:

- Grep for every reference occurrence of each type.
- Read the registry / section headings / changelog files to build the "truth"
  inventory.

For each reference, record: line number, pattern, linked ID, surrounding
description text, and the enclosing section it lives in (`## N.M.` it belongs
to).

#### Detecting Q-block scope (parent chapter vs sub-section)

Q-blocks (clusters of Q-refs at end of a chapter) need special handling because
their scope isn't always the technical enclosing section.

**Primary rule (target convention, variant A):** an explicit sub-section whose
title starts with `Open Questions` (English) or `Відкриті питання` (Ukrainian) —
e.g., `### 5.7. Відкриті питання`, `### 5.7. Open Questions` — is a Q-block
scoped to the parent **Chapter N**. The sub-section number's prefix (`5.X` →
Chapter 5) gives the scope; the title just declares "this is the Q-block". The
detection uses `starts with`, so decorated variants
(`Open Questions of Chapter 5`, `Open Questions — registry`, etc.) also match.
For other languages, extend the detection pattern with the equivalent phrase
(e.g., German `Offene Fragen`, French `Questions ouvertes`).

If neither pattern matches, treat the Q-ref as scoped to the enclosing
sub-section it textually lives in (the normal case for inline refs sprinkled
through body text).

### Step 2 — Classify each reference

```
for each reference ref in target doc:
    if ref points to a valid target AND description matches target's topic:
        → status: OK (no action)
    else:
        → status: SUSPECT → run Step 3 decision tree
```

**"Description matches target's topic"** is a semantic check, not string match.
Example:

- link `[Q5](#q5): Multi-tenancy — isolate tenants from day one?` MATCHES
  registry entry `Q5. Multi-tenancy` (same topic, different wording)
- link `[Q5](#q5): Model routing — how do we gauge request complexity?` DOES NOT
  match registry entry `Q5. Multi-tenancy` (description talks about routing,
  target is tenancy — different topics)

### Step 3 — Decision tree for suspect references

Notation:

- `<desc>` = description text of the broken reference
- `S` = section (or chapter, if Q-block) in the target doc where the reference
  lives — see Step 1 "Detecting Q-block scope" for chapter vs sub-section
- `target_topic` = what the linked anchor actually points to in the registry

```
if <desc> topically relevant to S:
    # The description is legitimate for this section — find its real target

    # 3a. Already covered in body (no Q needed)?
    if <desc> is fully answered in the document body (not as open question):
        → action: remove reference, optionally replace with body link
                  ("see X.Y")
        → done
    if <desc> is partially covered in body but still open:
        → note partial coverage in next steps; keep question open
        → continue to 3b

    # 3b. Search registry for a matching Q
    match = search_registry(<desc>)
    if match:
        → action: fix link to match.qn (keep desc)
        → done

    # 3c. Search archive for a matching open question
    match = search_archive(<desc>)
    if match found AND match classified as "open":
        → action: add new Q to registry with provenance note
                  ("restored from archive <source>, lost during ...");
                  fix link to new Q
        → done
    if match found AND match classified as "decided":
        → action: remove reference (topic is decided — it's body-knowledge now)
        → done
    if match is ambiguous (cannot classify open vs decided):
        → flag to user

    # 3d. Not found anywhere
    → action: remove reference (topic is relevant to S but nowhere tracked)
    → note the removal in summary for user visibility

else:  # <desc> NOT relevant to S
    # The reference may be misplaced, OR the label may be wrong for the link

    # 3e. Does the actual linked target fit this section?
    if target_topic relevant to S:
        → action: replace <desc> with target_topic (link stays, label fixed)
        → done

    # 3f. Neither desc nor target fits — is this a misplaced reference?
    where = search(registry + archive + body) for <desc>
    if <desc> found in a different section X.Y that fits better:
        → action: move reference to section X.Y (or delete if orphan in S
                  and duplicate in X.Y)
        → note migration in summary
    else:
        → action: remove reference (neither label nor target make sense here)
        → note the removal in summary
```

### Step 4 — Determine mode and present

**Canonical** = source-of-truth content (Q-registry entries, core definitions
and decisions in the body). Changes to canonical content affect everyone relying
on the doc, so they deserve review. Non-canonical / mechanical changes (label
fixes, stale numbers, renamed anchors) are low-risk and can ship directly.

Use per-reference mode selection, not one mode for the whole audit:

| Situation                                           | Mode                                  |
| --------------------------------------------------- | ------------------------------------- |
| Mechanical fix (typo, stale numbering, shift)       | **Act-batch**                         |
| Decision is unambiguous per tree above              | **Act-batch**                         |
| Multiple unambiguous fixes                          | **Act-batch**, single diff for review |
| Adds/removes canonical content (new Q, deleted ref) | **Plan**                              |
| Dead end (flag to user)                             | **Plan**                              |
| Change touches canonical doc authority              | **Plan** by default unless trivial    |

Rationale: canonical changes should be reviewed before landing; mechanical fixes
are low-risk and benefit from just applying to reduce friction.

**Plan mode output**: Markdown table or list of proposed changes, grouped by
category (mechanical, canonical, dead-end). Show line, before, after, and
**why**. Wait for user approval.

**Act-batch mode output**: Apply edits, run the project's formatter if one is
configured (see `## Formatting` below), then show `git diff` for review. User
can revert if anything is off.

### Step 5 — Dead ends (flag to user)

Flag these — do not guess:

- Ambiguous archive match (can't tell if open or decided)
- Reference where both `<desc>` and `target_topic` are equally relevant to
  section S (don't know which was intended)
- New Q needs wording that requires domain judgment
- Body coverage is partial and open/closed status requires user intent

When flagging, write concretely: show the reference, surrounding context, what
the algorithm found, and what options are available. Don't write vague "user
review needed".

## Output format

### Plan report

````markdown
## Cross-reference audit: <doc>

### Mechanical fixes (will apply if approved)

| #   | Line | Before | After | Why |
| --- | ---- | ------ | ----- | --- |
| M1  | ...  | ...    | ...   | ... |

### Canonical changes (need approval)

**C1.** <description of change> — <why>

```
<diff or proposed text>
```

### Dead ends (need your judgment)

**D1.** <reference> at line <N>:

<context>

Options: <list>

### Summary

- Total refs scanned: N
- OK: X
- Suspect: Y (M mechanical, C canonical, D dead-end)
````

### Commit message

If the skill is invoked as part of a commit workflow, propose a commit message
that names categories of fixes. Example:

```
[<task>] <doc>: audit cross-refs, <key changes summary>

- Mechanical: <M1..Mn summary>
- Canonical: <C1..Cn summary>
```

## Examples

_The worked cases below are fictional but representative — the algorithm is
language-neutral, so surface forms vary while the decisions don't._

### Example 1 — Misplaced Q-reference

**Input**: `architecture.md`, line 210:

```
> - → [Q4](#q4): Rate limiting — how do we throttle per-tenant calls under burst?
```

**State**: Q4 in registry is "Cache invalidation". No registry Q about rate
limiting. Archive (`archive/design-notes.md`) Part 3 has the original question
"Rate limiting: throttling per-tenant calls under burst load?" — classified
`open`.

**Decision tree path**: Step 3 → `<desc>` relevant to S (chapter 5 is API
Gateway; Q-block scope detected via the explicit Open-Questions sub-section) →
3b: no registry match → 3c: archive match, classified open → add new Q to
registry with provenance, fix link.

**Action**: Added Q21 to registry with provenance note ("restored from archive
Part 3, lost during registry renumbering"), changed link `[Q4](#q4)` →
`[Q21](#q21)`.

**Mode**: Plan (canonical change — adds Q to registry).

### Example 2 — Stale label

**Input**: `architecture.md` line 155:

```
Some teams call this "scatter-gather"; we keep both terms for now (Q-n2).
```

**State**: `Q-n2` is legacy "Q-new-2" notation from an earlier draft. That
question was promoted to `Q23` in the registry. Same topic, same anchor
semantics.

**Decision tree path**: Step 3 skipped (no broken link — `(Q-n2)` just isn't a
proper markdown link). Caught at Step 1 as a non-standard form. Fixed
mechanically.

**Action**: `(Q-n2)` → `([Q23](#q23))`.

**Mode**: Act-batch (mechanical — trivial rename).

### Example 3 — Section shift

**Input**: `architecture.md` line 480:

```
Also — the "idempotency-key reaper" (6.2).
```

**State**: Section 6.2 is "Retry & backoff" — doesn't define the
"idempotency-key reaper". The term is defined in section 7.4.

**Decision tree path**: Step 2 → pattern `(6.2)` points to section 6.2 but the
surrounding term doesn't appear there → suspect. Step 3e for section-refs: does
the target section (6.2) have the term? No. Where does the term appear? 7.4.

**Action**: `(6.2)` → `(7.4)`.

**Mode**: Act-batch (mechanical — numeric shift).

## Notes on working with the user

This skill formalizes an algorithm developed in partnership — the user values
**why-based** decisions and dislikes silent automation on canonical content.

- Never delete a reference silently "because no match found" — at minimum note
  in the summary.
- Prefer **keeping** existing links unless strong evidence they're wrong
  (minimally-invasive principle).
- When both `<desc>` and `target_topic` are plausible, default to keeping the
  link and updating the label to match target.
- Canonical changes (add/remove Q entries, rewrite authoritative content):
  always Plan mode, even if algorithm says "unambiguous".

### Related but out of scope

This skill audits **reference consistency** (link → target alignment). It does
NOT audit **question-status drift** — whether open questions in the registry are
still actually open, or have been silently answered in the body. That's a
different task with different heuristics (reading body, judging coverage,
deciding status). Consider it a sibling skill (`audit-open-questions`, not yet
created) to invoke when the need arises.

## Formatting

Run a formatter after applying edits so hard wrap / line length stays consistent
with the rest of the doc. Formatter selection — in this order of preference:

1. **Project-configured formatter**: detect via `package.json` scripts
   (`format`, `format:check`), pre-commit hooks, or a config file (`.oxfmtrc*`,
   `.prettierrc*`, `.editorconfig`). If found — use it, the project owner has
   decided the conventions.
2. **Globally available formatter**: if no project config but a formatter is on
   `PATH` (check in order: `oxfmt`, `prettier`). Use one of those — consistency
   is better than nothing, even if the project didn't ask.
3. **Skip with a note**: if neither available, apply edits and state in the
   summary "no formatter detected — please check wrapping manually". Don't guess
   at formatting manually — that introduces inconsistency.

When invoked from a Claude Code session where `CLAUDE.md` or other context
already documents a formatter convention, the parent agent context is sufficient
— the skill doesn't need to rediscover. This section is the fallback when no
parent context exists (e.g., fresh skill invocation from a different agent).
