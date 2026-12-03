---
name: are-you-sure
description: Challenge a proposed technical solution before adopting it.
disable-model-invocation: true
---

# Are You Sure?

Challenge the latest concrete technical proposal before adopting it. Stay read-only (leave tracked files, config, dependencies, and persistent state untouched; delete temporary diagnostic files).

Follow `docs/evidence-model.md` when present (otherwise verify load-bearing claims against the checkout, seek counter-evidence before reporting, and note unknowns with impact and cheapest check).

## 1. Frame the goal and hand off

State the real problem, core goal, and hard constraints in one neutral sentence, without the proposal's mechanisms. Ask one focused question and wait only if no concrete proposal exists or an unresolved user trade-off changes the verdict.

When this session already reasoned through the proposal, dispatch Steps 2 and 3 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context), passing Steps 2 and 3 inline, the one-sentence goal, the proposal, and known file paths. Otherwise run Steps 2 and 3 inline (noting if fresh-context isolation was absent).

## 2. Falsify the premises

Treat the proposal as unverified. Inspect target code, config, tests, and relevant docs from the known paths, prioritizing counter-evidence that disproves a load-bearing assumption or renders the change unnecessary. Search references for modified or relied-upon shared contracts to verify real call sites, and run safe local checks when decisive.

**Done when**: every load-bearing assumption has a `file:line` citation, a check result, or an explicit uncertainty with impact and cheapest check.

## 3. Challenge against alternatives

Focus strictly on what decides whether the goal is met and at what cost:

- **Effectiveness**: Does the proposal meet the goal and constraints after falsification?
- **Simplicity**: Test the strongest simpler alternative (doing nothing, deferring, reusing an existing capability, or trimming scope) against the same benchmark.
- **Consequences**: What coupling, lifetime or ordering risk, migration cost, security exposure, or maintenance burden does adoption add?

## 4. Deliver the verdict

Recommend adopting as-is only when load-bearing assumptions hold and evidence rules out the strongest simpler alternative. Reply in the user's language with:

- **Goal**: the one-sentence benchmark.
- **Verdict**: **Adopt as-is**, **Simplify or modify**, **Replace or drop**, or **Hold** (missing facts or user trade-off).
- **Findings**: concise, evidence-backed points for Effectiveness, Simplicity (vs the strongest simpler alternative), and Consequences.
- **Recommendation**: concrete edits, the simpler alternative, or the single question needed to unblock a Hold.
