---
name: save-my-skill
description: Evaluate a skill against its core intent for alignment and simplicity, applying clear fixes directly and raising only real trade-offs.
disable-model-invocation: true
---

# Save My Skill

Evaluate a target skill against its **core intent** for alignment and simplicity, apply clear fixes directly, and pause only for genuine **intent forks**.

## 1. Locate and isolate

Locate the target `SKILL.md` and the user's **core intent** (from the request or current session); if either is missing, ask one short question and wait.

If this session authored, edited, or reasoned about the target skill, dispatch Step 2 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context), passing only Step 2 verbatim, the target path, and the core intent (omit parent chat reasoning); if no sub-agent is available, run Step 2 inline and note missing isolation. Otherwise run Step 2 inline.

## 2. Audit

Stay read-only. Read only the target `SKILL.md`, any local files it explicitly links to, any skills it explicitly calls, and the enclosing repository's `AGENTS.md` (if present).

Test every clause, step, and external reference against two lenses:

- **Alignment**: anything that weakens or contradicts the core intent or `AGENTS.md`, plus any gap where a cold agent would miss the intent, hit an undefined boundary, or slip past an unenforceable rule.
- **Simplicity**: any ceremony (extra steps, coined terms, completion criteria, templates, recording rules) or duplication across the inspected files that slows down work better reasoned through directly.

Before proposing to cut or loosen a clause, steelman why it exists: keep the finding only when the burden outweighs the protection or a simpler guard covers the same risk.

**Return**: each confirmed issue with its exact passage, why it hurts alignment or adds burden, a concrete fix (or options for an **intent fork**), and whether it is a **clear fix** (settled by the core intent and applicable rules) or an **intent fork** (multiple valid behaviors materially change direction, boundaries, or trade-offs).

## 3. Apply clear fixes

Re-verify any sub-agent findings against current files and drop false positives. On review-only requests, skip editing and go to Step 4.

Otherwise, apply every **clear fix** directly to the target `SKILL.md`: integrate changes cleanly so the file reads as if **written fresh** for its current state. Leave any **intent fork** unedited.

## 4. Reply

Reply in direct, plain conversation without a formal report or verdict template:

- If the skill is already aligned and lean, say so plainly.
- When edits were applied, summarize what changed and why.
- Present only remaining **intent forks** (or findings on a review-only request) with the exact passage, why it matters, and concrete options or edits.
