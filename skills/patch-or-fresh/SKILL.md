---
name: patch-or-fresh
description: Design a clean shape for existing code in a fresh context, audit surviving constraints, and weigh reshape cost against keeping it local.
disable-model-invocation: true
---

# Patch or Fresh

Stay read-only until the user confirms.

## 1. Frame and Isolate

1. State the required behavior and invariants in one plain sentence, independent of current code layout or prior proposals. If unsettled, ask one focused question and stop.
2. Read enclosing `AGENTS.md` (or `CLAUDE.md`), `docs/product-scope.md`, `docs/evidence-model.md`, and the directly relevant `docs/architecture/<module>.md` where present to collect:
   - **Locked boundaries**: confirmed product rules, declared external, API, wire, or schema contracts, and unwritten user constraints from earlier chat.
   - **Verification mode**: whether touched changes have automated checks or rely on manual runtime verification.
3. Choose Step 2 isolation:
   - If this session already inspected the target code or discussed a fix or plan, dispatch Step 2 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context). Pass only (omit all prior reasoning, diagnoses, and proposed implementations):
     - Step 2 verbatim (do not assume external skill files are readable)
     - the one-sentence goal, locked boundaries, and verification mode
     - affected subsystem or entry points (not a patch-narrowed file list) and doc paths from 1.2
     If no sub-agent is available, run Step 2 inline and note missing isolation in Step 3.
   - Otherwise (cold start), run Step 2 inline.

## 2. Design Fresh, Audit Reality, and Price Cost

Stay read-only (no edits to files, configs, or persistent state). Follow `docs/evidence-model.md` if present (otherwise cite inspected `file:line` for every claim, seek counter-evidence before calling existing logic expired, and report load-bearing unknowns as `Unresolved` with unknown, inspected scope, impact, and cheapest check).

1. **Inspect within 1 hop**: read provided repo docs, target files in full, and **at most 1 hop** of direct callers, producers, consumers, and owning tests via targeted symbol lookup. Widen to the immediate owning boundary only when an entry point is clearly a downstream symptom. On wide 1-hop fan-out, inspect a representative slice and mark uninspected fan-out `Unresolved` only if it could flip the shape or call.
2. **Design from zero**: set aside current internal layout to design the cleanest data model, interface, ownership, and control flow for the required behavior and surviving responsibilities within locked boundaries and repo conventions.
3. **Audit mismatches with counter-evidence**: compare the fresh shape against current code, direct callers, secondary paths, and recorded rationale in docs or comments. Classify each mismatch as:
   - **Expired drift**: stale assumptions, duplicate or split flow, or mutable internal contracts safe to replace in sync.
   - **Load-bearing constraint**: locked boundary, live invariant, edge case, or still-valid recorded rationale that must survive (reconcile the fresh shape to honor it).
   - **`Unresolved`**: ambiguous legacy behavior or capped fan-out that could flip the shape or call.
4. **Price the call**: weigh the concrete friction of keeping the change local against the structural gain and landing cost of the reconciled fresh shape (touched files, cross-boundary ripple, reversibility risk, and verification burden under the repo's verification mode, especially manual runtime checks). Pick one call:
   - **Keep local**: existing structure fits cleanly, or the fresh shape buys only marginal polish for the ripple and verification cost (zero shims or deferred debt).
   - **Reshape now**: structural gain clearly beats ripple and verification cost within a bounded scope, syncing all touched callers, tests, and living docs in one pass.
   - **Split or fork**: reshaping fixes real structural friction, but wide ripple, heavy verification, an unvalidated direction, or any temporary shim or deferred debt creates a real trade-off. Price both paths (clean reshape vs. local change with explicit friction or debt) and state a lean.
   If an `Unresolved` item can flip the call, recommend running its cheapest check first.
5. **Return**: the call (and any check-first note), reconciled fresh shape, local-change friction vs. reshape cost (touched files, verification burden, and any 1-hop cap), classified mismatches with `file:line` evidence, and any `Unresolved` items.

**Done when**: target files and 1-hop callers, producers, consumers, and tests are inspected (or capped), every mismatch is classified with `file:line` evidence or marked `Unresolved`, the fresh shape honors every surviving constraint, and the call weighs concrete local-change friction against reshape landing cost.

## 3. Present the Call and Hand Off

Carry the sub-agent's call, mismatches, constraints, cost breakdown, and `Unresolved` items intact into the reply. State any parent disagreement separately with `file:line` evidence; never silently replace the sub-agent's call.

Reply concisely in the user's language, call first:

- **Call & next step**: `Keep local`, `Reshape now`, or `Split or fork`, any missing-isolation note, and post-confirmation path (run the cheapest check first if an `Unresolved` item can flip the call, direct edits for single-session work, or calling the Skill tool with `"spec-authoring"` for multi-seam or high-rework-risk work).
- **Requirement & locked boundaries**: one-sentence goal, locked boundaries, and verification mode.
- **Shape & constraints**: reconciled fresh shape (or one line on why reshaping is not worth the cost under **Keep local**), cleared drift, and surviving load-bearing constraints.
- **Cost & scope** (or **Priced paths & lean** under **Split or fork**): local-change friction vs. reshape cost (touched files and verification burden), plus any 1-hop cap.
- **`Unresolved` items** (omit if none): uncertainties that could flip the call.

Stop and wait for explicit user confirmation (or a path choice under **Split or fork**) before editing files or authoring a spec.
