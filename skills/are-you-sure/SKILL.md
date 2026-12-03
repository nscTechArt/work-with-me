---
name: are-you-sure
description: Single-pass sanity check to falsify a concrete technical proposal and test simpler alternatives before adopting it.
disable-model-invocation: true
---

# Are You Sure?

Run a **single-pass**, read-only sanity check on the latest concrete technical proposal before adopting it.

## 1. Frame the goal and isolate

Restate the underlying problem, desired behavior, and locked constraints in one neutral sentence, independent of the proposal's mechanism. If no concrete proposal or clear goal exists yet, ask one focused question and stop.

When this session already proposed or reasoned through the proposal, isolate Step 2 in a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context). Hand it only Step 2, the neutral goal, the proposal, known file paths, and any `AGENTS.md` or `docs/evidence-model.md` in the repository, omitting prior chat reasoning and conclusions. Run Step 2 inline only when no sub-agent is available (noting missing isolation) or when the proposal came cold from the user or an external source.

## 2. Falsify the load-bearing premises

Keep all files, config, dependencies, and persistent state untouched. Follow `docs/evidence-model.md` when present, and limit inspection to **targeted reads** of directly affected files, contracts, config, and relevant `docs/`, stopping reads once both checks below are settled.

1. **Falsify 1 to 3 load-bearing premises**: test the assumptions most likely to break correctness, violate `AGENTS.md` or `docs/product-scope.md`, or prove the change unnecessary. Seek counter-evidence in primary code and config first; run a small local check only when the repository permits execution and static inspection cannot settle a premise.
2. **Test one simpler alternative**: compare the strongest simpler path (doing nothing, deferring, trimming scope, or reusing an obvious sibling or shared helper) against the neutral goal.

Classify each issue as **Blocking** (a premise fails, a contract or scope breaks, or a simpler path clearly wins) or **Minor** (a local tweak or simplification safe to apply during implementation).

**Done when**: every tested load-bearing premise and the simpler alternative has `file:line` or check evidence, or a three-part uncertainty (unknown, impact, cheapest check).

## 3. Deliver a single-pass exit

If Step 2 ran in a sub-agent, preserve its returned findings intact and state any disagreement separately. Reply in the user's language with a concise exit summary (no second pass is expected unless the core goal or architecture changes):

- **Goal**: the one-sentence benchmark.
- **Verdict**:
  - **Proceed**: premises hold and no **Blocking** issue exists.
  - **Revise**: the goal stands, but a **Blocking** issue must change before coding.
  - **Drop or replace**: a core premise fails, or doing nothing or a simpler path beats the proposal.
  - **Hold**: missing facts or an unresolved user trade-off prevents a call.
- **Findings**: one-line status with `file:line` or check evidence for each load-bearing premise, the simpler alternative tested and why it wins or loses, plus any **Blocking** issues, optional **Minor** simplifications, or **Hold** uncertainties (unknown, impact, cheapest check).
- **Next step**: go-ahead to implement, the exact fix to apply before coding, the simpler path to take, or the single question needed to unblock a **Hold**.
