---
name: spec-review
description: Fast read-only document check of .scratch/<slug>/spec.md and open tickets for rework-causing defects.
disable-model-invocation: true
---

# Spec Review

Fast, single-pass, read-only document gate for `.scratch/<slug>/` before coding: read only markdown docs (never source code) and stop after delivering the Verdict without editing files.

## 1. Pin Target and Isolate

Resolve one `.scratch/<slug>/` from the request, or the sole `.scratch/<slug>/` containing `spec.md`. Stop and ask if ambiguous or if `spec.md` is missing.

Collect paths for `spec.md` and, when present, `issues/*.md`, enclosing `AGENTS.md`, `docs/product-scope.md`, and touched `docs/architecture/<module>.md`.

In a fresh session, run Step 2 inline. Otherwise, dispatch Step 2 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context), passing only Step 2 verbatim (do not assume external skill files are readable) and the collected paths, omitting prior chat reasoning; if no sub-agent is available, run Step 2 inline and note missing isolation in the Verdict.

## 2. Audit Documents

Read only the provided markdown files (no source code, edits, builds, or tests). Report only rework-causing defects under **Blocking** and load-bearing unknowns or ungrounded premises under **Gaps** (skip prose cleanup, settled direction, and single-unit internals).

Check four areas, testing every candidate Blocking finding and Gap against the provided docs for counter-evidence:

1. **Cross-seam contracts and boundaries**: conflicting units, ranges, encodings, formats, ownership, execution order, or defaults across seams in `spec.md` and open tickets, or missing boundary or state rules (edge states, lifecycle transitions, or state invalidation).
2. **Ticket coverage and order (when `issues/*.md` exist)**: uncovered spec contracts not already delivered by `done` tickets, or missing, invalid, or cyclic `Blocked by` dependencies (treating `done` tickets as satisfied).
3. **Scope and invariants**: breaches of any provided `AGENTS.md`, `docs/product-scope.md`, or `docs/architecture/<module>.md`.
4. **Ungrounded premises and unknowns**: load-bearing assumptions about existing code without `file:line` citations, or unresolved unknowns blocking coding (report under **Gaps**).

Return:

- **Blocking**: spec or ticket `file:line`, direct evidence (conflicting `file:line` or checked doc scope showing absence), failure consequence, and smallest fix.
- **Gaps**: what is unknown or ungrounded (`file:line`), design impact, and cheapest check.

**Done when**: all four areas are checked across the provided docs, and every Blocking finding and Gap survived counter-evidence checks with direct evidence.

## 3. Deliver the Verdict

Keep sub-agent findings and gaps intact and derive the Verdict from them; state any parent disagreement separately with direct evidence from the provided docs.

Reply concisely in the user's language, verdict first:

- **Verdict** (first match wins): `Hold` (gaps), `Revise` (Blocking findings), or `Ready` (neither), with counts, `.scratch/<slug>/` path, and any missing-isolation note.
- Non-empty sections only: **Blocking** (highest impact first), **Gaps**, then any parent disagreement.
