---
name: before-we-start
description: Align direction, boundaries, and true forks with the user before heavy work.
disable-model-invocation: true
---

# Before We Start

Align direction, scope boundaries, and **true forks** before changing code or doing heavy design, spending human attention only where judgement changes the outcome. Stay **read-only** while aligning; only an approved **spike** may touch files temporarily, and its changes must be reverted before continuing.

## 1. Ground in facts

Read relevant files, enclosing `AGENTS.md` or `CLAUDE.md`, and referenced `docs/` to verify current state, locked rules, and inspectable facts. For broad unfamiliar lookups, dispatch a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context).

Pause before Step 2 if grounding hits a blocker, then resume Step 1 once resolved:

- **Goal unsettled**: ask one root question to settle direction and wait.
- **Static inspection insufficient**: when critical choices turn on runtime behavior, deep coupling, or interactive feel, propose a **spike** stating its goal, bounds, and what it resolves. After approval, run it within bounds, revert all temporary changes, and resume Step 1 with the findings.

**Done when**: every inspectable fact and locked rule bearing on the task is verified from files, docs, or spike findings.

## 2. Surface assumed defaults

Present **assumed defaults** on an **opt-out** basis before any questions, or alone when no forks remain:

- Settled technical choices, conventions, and clear winners.
- Scope, covering both included work and explicit exclusions.
- Load-bearing assumptions whose failure forces rework.

Keep lines scannable and scale length to real risk.

**Done when**: scope, settled choices, and rework-risk assumptions are explicit for opt-out.

## 3. Resolve true forks

Ask only about **true forks**: choices where multiple valid options exist, reversal is costly or the visible result changes materially, and user preference decides. Zero forks is valid.

- Ask the highest-leverage fork first when it shapes later choices, and batch up to three independent forks together.
- Note any shifted downstream defaults in one line before asking follow-up forks.
- Frame each option by concrete outcomes, trade-offs, and reversibility cost. Keep sharp domain terms with a brief gloss when unfamiliar, and name a recommended option when one fits best.

**Done when**: every true fork is framed with concrete trade-offs and settled with the user.

## 4. Confirm

Present a brief final check of the settled direction, scope, and active defaults, then stop and wait for explicit go-ahead. Answering a fork settles only that choice; begin file edits or heavy design only after the user explicitly confirms this final check.

**Done when**: the user explicitly confirms this final check.
