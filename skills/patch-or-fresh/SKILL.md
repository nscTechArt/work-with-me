---
name: patch-or-fresh
description: Re-examine an upcoming change to existing code from zero to decide whether to fit as-is, reshape cleanly, or fork on trade-offs.
disable-model-invocation: true
---

# Patch or Fresh

Stay read-only until the user confirms.

## 1. Frame and Isolate

1. State the needed behavior and invariants in one plain sentence, independent of current layout or prior plans. If unsettled, ask one focused question and stop.
2. Read enclosing `AGENTS.md` (or `CLAUDE.md`), `docs/product-scope.md`, `docs/evidence-model.md`, and relevant architecture or convention docs where present to separate **locked boundaries** (confirmed product rules and declared external, wire, API, or schema contracts) from mutable internals.
3. Choose Step 2 isolation:
   - If this session already inspected the target code, or a fix or plan has been proposed or discussed, dispatch Step 2 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context). Pass only: Step 2 verbatim (do not assume the sub-agent can read skill files outside the repository), the one-sentence requirement, locked boundaries, affected subsystem or entry points (not a patch-narrowed file list), and the repo doc paths read in 1.2. Omit all prior chat reasoning and conclusions. If no sub-agent is available, run Step 2 inline and note explicitly that fresh-context isolation was absent.
   - Otherwise (cold start on this change), run Step 2 inline.

## 2. Design From Zero and Audit Reality

Keep every repository file, config, and persistent state untouched. Follow `docs/evidence-model.md` if present (otherwise cite inspected `file:line` for every claim, seek counter-evidence before calling existing logic expired, and report load-bearing unknowns as `Unresolved` with unknown, inspected scope, impact, and cheapest check).

1. **Inspect**: read provided repo docs (if not already read), target files in full, direct callers, producers, consumers, and owning tests; widen to the owning layer (and its architecture doc, if present) if an entry point is only a symptom of an upstream boundary. Sample one representative sibling module only when checking conventions or cross-module patterns; state the inspected scope explicitly for wide fan-out.
2. **Design from zero**: set aside current internal layout and abstractions to design the cleanest data model, interface, ownership, and control flow for the required behavior and surviving module responsibilities within locked boundaries and repository conventions.
3. **Audit every mismatch**: compare the fresh shape against current code, checking callers, producers, consumers, secondary paths, and recorded rationale in docs or comments for counter-evidence. Classify each mismatch as:
   - **Expired drift**: stale assumptions, duplicate or split flow, or mutable internal contracts and call shapes safe to replace in sync.
   - **Load-bearing constraint**: locked boundary, live behavioral invariant, edge case, or still-valid recorded rationale that must survive (reconcile the fresh shape to honor it).
   - **`Unresolved`**: ambiguous legacy behavior or uninspected fan-out that could change the design.
4. **Return**: reconciled fresh shape, classified mismatches with `file:line` evidence, affected file set (targets, direct callers, producers, consumers, owning tests, living docs, and peer modules intentionally left untouched, if any), and any four-part `Unresolved` items.

**Done when**: every in-scope file and direct caller, producer, or consumer is inspected (or explicitly bounded), every mismatch is classified with `file:line` evidence or marked `Unresolved`, and the fresh shape honors every surviving load-bearing constraint.

## 3. Settle Landing Mode and Hand Off

Carry every sub-agent mismatch, constraint, and `Unresolved` item intact into the reply; state any parent disagreement separately with `file:line` evidence.

Select one landing mode from inspected facts (any temporary shim or deferred debt requires an explicitly chosen **True fork**):

- **Fits as-is**: current structure matches cleanly; proceed with minimal scope.
- **Direct reshape**: reshaping core code and syncing all affected callers, producers, consumers, tests, and living docs yields clear net gain within a contained blast radius.
- **True fork**: minimal patching (or a temporary transition with explicit debt) vs. a full clean reshape trades structural friction against wide blast radius or an unvalidated direction. Price both paths (touched files, patch friction or deferred debt, end-state gain, reversibility risk) and state a lean.

Reply concisely in the user's language, verdict first:

- **Verdict & next step**: landing mode, isolation note (if absent), and post-confirmation path (direct edits for single-session work, or calling the Skill tool with `"spec-authoring"` when work spans multiple seams or carries high design or rework risk).
- **Requirement & locked boundaries**: one-sentence goal and hard constraints.
- **Shape & constraints** (for **Fits as-is**, keep only surviving constraints or mismatches, or omit if none): fresh shape, cleared drift, and surviving load-bearing constraints.
- **Scope** (or **Priced paths & lean** under **True fork**): affected files and peer modules intentionally left untouched (if any).
- **`Unresolved` items** (omit if none): uncertainties that could overturn the call, with inspected scope, impact, and cheapest check.

Stop and wait for explicit user confirmation (or a path choice under **True fork**) before editing files or authoring a spec.
