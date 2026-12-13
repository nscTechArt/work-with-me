---
name: are-you-sure
description: Fast, bounded read-only falsification check on a concrete technical proposal before coding.
disable-model-invocation: true
---

# Are You Sure?

Stay read-only until the user confirms.

## 1. Frame and Isolate

1. Restate the goal (problem, desired behavior, and user constraints) in one neutral sentence, independent of the proposal's mechanism; if the proposal or a non-circular goal is missing, ask one focused question and stop.
2. From current context alone (no extra file reads), list the 1 to 3 riskiest load-bearing assumptions with any known `file:line` anchors (neutral claims and locations only).
3. Choose Step 2 isolation:
   - If this session already inspected the target code or discussed the problem or proposal, dispatch Step 2 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context). Pass only (no prior reasoning or conclusions):
     - Step 2 verbatim (do not assume external skill files are readable)
     - the neutral goal, the proposal, the assumptions with anchors, and affected paths
     - paths to enclosing `AGENTS.md` (or `CLAUDE.md`) and `docs/product-scope.md` if present
     If no sub-agent is available, run Step 2 inline and record missing isolation in Step 3.
   - Otherwise (cold start), run Step 2 inline.

## 2. Falsify Within Scope

Stay read-only. Limit reads to the provided `AGENTS.md` and `docs/product-scope.md` (ignore other doc routes inside `AGENTS.md`), directly touched files and active config or serialized settings, relevant sibling files in the same directory, and **at most one hop** of direct dependencies (callees, types) and direct callers or consumers. Use targeted symbol lookup for 1-hop references rather than repo-wide scans. On wide 1-hop fan-out, inspect the relevant slice and mark uninspected fan-out `Unresolved` only if it could flip the verdict.

A **`Blocking`** defect is a correctness failure, broken contract or invariant, or hard `docs/product-scope.md` violation found in scope. Label every `Falsified` assumption or `Blocking` defect **fatal** (invalidates the approach or makes the change unnecessary) or **fixable** (a targeted pre-code change resolves it).

Start with the assumption most likely to kill the proposal, and **stop early** on any fatal finding.

1. **Falsify 1 to 3 load-bearing assumptions**: treat provided assumptions and paths as starting leads, and reframe or swap in any sharper load-bearing risk exposed by the proposal, scope docs, or in-scope code. Check `file:line` counter-evidence first; run a tiny read-only local check only if repo policy allows local execution and it writes no files or build artifacts. Grade every assumption:
   - **`Falsified (fatal | fixable)`**: disproved by code, active config, project rules, or check output.
   - **`Confirmed`**: verified in scope with no counter-evidence found.
   - **`Unresolved`**: runtime-only, missing external state, conflicting evidence, or verdict-flipping uninspected fan-out (state: unknown, checked scope, impact, cheapest check).
2. **Test the strongest credible simpler alternative**: prefer reusing in-scope logic or trimming scope when the goal is verified; test doing nothing or deferring only when questioning whether the change is needed at all. Check it in scope and judge whether it **wins**, **loses** (misses a verified requirement), or stays **`Unresolved`** (including an unsettled user trade-off).

**Return**: checked scope (including any fan-out cap), graded assumptions, simpler alternative (or early-exit note), and any `Blocking` or `Unresolved` items, each with `file:line` or check evidence.

**Done when**: either a fatal finding triggered early exit, or every listed assumption (including any swapped in) and the simpler alternative are settled in scope with every `Unresolved` item carrying all four fields.

## 3. Deliver the Verdict

If Step 2 ran in a sub-agent, keep its findings intact and derive the verdict from them. State any parent disagreement separately with `file:line` or check evidence; it may only tighten the verdict (`Proceed` -> `Revise` -> `Hold` or `Drop or replace`), or move `Drop or replace` to `Hold` on concrete proof the sub-agent misread a primary source, never relax to `Proceed` or `Revise`. Reply concisely in the user's language, verdict first:

- **Verdict** (first match wins):
  - **Drop or replace**: a fatal finding (`Falsified` or `Blocking`), or the simpler alternative wins.
  - **Hold**: any listed assumption or the simpler alternative is `Unresolved`, or an unsettled user trade-off blocks a call.
  - **Revise**: the goal and approach stand, with a fixable `Falsified` assumption or `Blocking` defect to change before coding.
  - **Proceed**: every listed assumption is `Confirmed`, the simpler alternative loses, and no `Blocking` defect exists.
- **Goal & scope**: neutral goal, checked scope, and missing-isolation note (if any).
- **Findings**: one-line status with evidence for each assumption, the simpler alternative (if reached), and any `Blocking` or `Unresolved` items.
- **Next step**: go-ahead to implement, the exact pre-code fix, the simpler path, `/patch-or-fresh` if legacy structural drift needs redesign, or the single question that unblocks a `Hold`.

Stop and wait for user confirmation before editing files.
