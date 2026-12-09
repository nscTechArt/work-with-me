---
name: are-you-sure
description: Single-pass read-only sanity check to falsify a concrete technical proposal and test a simpler alternative before adopting it.
disable-model-invocation: true
---

# Are You Sure?

Run a **single-pass**, read-only sanity check on a concrete technical proposal before adopting it.

## 1. Frame and Isolate

1. Restate the goal (problem, desired behavior, and user-stated constraints) in one neutral sentence, independent of the proposal's mechanism. If no concrete proposal or clear goal exists, ask one focused question and stop.
2. Choose Step 2 isolation:
   - If this session already proposed or reasoned through the proposal, dispatch Step 2 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context). Pass only: Step 2 verbatim (do not assume external skill files are readable), the neutral goal, the concrete proposal, known affected paths, and paths to enclosing `AGENTS.md` (or `CLAUDE.md`), `docs/evidence-model.md`, and `docs/product-scope.md` where present, omitting prior chat reasoning and conclusions. If no sub-agent is available, run Step 2 inline and note missing isolation in the verdict.
   - Otherwise (cold proposal from the user or an external source), run Step 2 inline.

## 2. Falsify Premises and Test a Simpler Alternative

Stay read-only (leave files, config, dependencies, and persistent state untouched). Follow `docs/evidence-model.md` when present; otherwise verify load-bearing claims at `file:line` across actual call sites and active config, seek counter-evidence first, and report load-bearing unknowns as **`Unresolved`** (unknown, inspected scope, impact, cheapest check).

Use **targeted reads** of provided repo docs, directly affected files, contracts, and active config, stopping once both checks are settled:

1. **Falsify 1 to 3 load-bearing premises**: test the assumptions most likely to break correctness, violate `AGENTS.md` or `docs/product-scope.md`, or make the change unnecessary. Run a small read-only local check only when the repository permits execution and static inspection cannot settle a premise. Grade each premise **`Confirmed`**, **`Falsified`**, or **`Unresolved`**.
2. **Test one simpler alternative**: pick the strongest viable simpler path for the neutral goal (doing nothing, deferring, trimming scope, or reusing an existing helper or sibling path), verify its feasibility in primary code and active config, and judge whether it beats the proposal, misses a verified requirement, or stays **`Unresolved`** (including when an unsettled user trade-off blocks a call).

Classify any contract, scope, or other defect found during inspection as **`Blocking`** (must change before coding) or **`Non-blocking`** (a local tweak safe during implementation).

**Return**: graded premises, the simpler alternative verdict, classified issues, and any `Unresolved` items, each with `file:line` or check evidence.

**Done when**: every tested premise is `Confirmed`, `Falsified`, or `Unresolved`; the simpler alternative is verified against primary code, active config, or check output, or marked `Unresolved`; and every `Unresolved` item includes all required fields.

## 3. Deliver a Single-Pass Verdict

Keep sub-agent findings and `Unresolved` items intact, and derive the verdict from them; state any parent disagreement separately with `file:line` or check evidence (it may tighten the verdict or force `Hold`, never relax it to `Proceed`). Reply concisely in the user's language, verdict first:

- **Verdict** (first match wins):
  - **Drop or replace**: a `Falsified` premise invalidates the approach or makes the change unnecessary, or the simpler alternative wins.
  - **Hold**: a load-bearing premise or the simpler alternative stays `Unresolved`, or an unsettled user trade-off blocks a call.
  - **Revise**: the goal and core approach stand, but a `Blocking` issue or fixable `Falsified` premise needs a targeted change before coding.
  - **Proceed**: all tested premises are `Confirmed`, the proposal beats the simpler alternative, and no `Blocking` issue exists.
- **Goal**: the one-sentence neutral benchmark.
- **Findings**: one-line status with evidence for each premise, the simpler alternative and why it wins, loses, or stays `Unresolved`, plus any `Blocking`, `Non-blocking`, or `Unresolved` items.
- **Next step**: go-ahead to implement, the exact pre-code fix, the simpler path, `/patch-or-fresh` if findings expose legacy structural drift needing redesign, or the single question that unblocks a `Hold`.

Stop read-only after this reply and wait for user confirmation before editing files or continuing.
