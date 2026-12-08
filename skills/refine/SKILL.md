---
name: refine
description: Simplify selected scope while preserving intended behavior, reusing repository patterns, and fixing verified in-scope bugs directly.
disable-model-invocation: true
---

# Refine

## 1. Resolve scope and baseline

Inspect `git status` and pick the first matching target:

1. **Explicit scope**: requested files, symbols, diff, commit or range, or named area.
2. **Conversation target**: concrete files, symbols, or changes already under discussion.
3. **Local changes**: unstaged, staged, and relevant untracked changes.
4. **HEAD**: latest commit.

Note the intended behavior and contracts to preserve (post-change behavior for diffs, local changes, or commits). For those targets, edit only the changed and directly coupled code in those files; read surrounding code as context.

If this session authored, edited, or reasoned about the target, dispatch Step 2 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context), passing Step 2 inline with the scope, baseline, target files or diff, and relevant docs; if unavailable, run inline and note the missing isolation. Otherwise run Step 2 inline.

## 2. Find simplifications

Examine every file or symbol in scope in context across two passes:

- **Inward**: cut redundant state, indirection, branching, dead paths, obsolete comments, and repeated work or allocations.
- **Outward**: check the enclosing module and direct callers or callees for reusable helpers, mergeable duplicates, sibling patterns, and conventions; confirm matching preconditions and lifecycles, and keep distinct concepts separate. Search shared utilities or sibling modules when the scope introduces new utility logic, a reusable helper, or repeated non-trivial blocks.

Also record any verified incidental bug. Account for every file or symbol in scope (noting when none have candidates), returning each candidate with its location, evidence, proposed change, and any behavior or decision risk.

## 3. Apply safe edits

Re-verify any sub-agent candidates against current files. On review-only requests, skip editing and go to Step 4. Otherwise stay in scope without disturbing unrelated local changes, and defer unresolved product, contract, compatibility, or API choices:

- **Simplifications**: apply only when net complexity drops and behavior stays equivalent across inputs, error paths, ordering, and lifecycles; defer when intent or hidden callers (reflection, serialization, ABI) are uncertain.
- **Verified bugs**: fix directly when both defect and fix are unambiguous.

## 4. Verify and report

After edits, verify per repository rules using the narrowest checks covering the edited scope (or static seam and caller checks when execution is disallowed), and confirm the diff stays in scope. Report:

- **Applied changes** (when edited): simplifications with rationale, in-scope bug fixes separately with behavior impact, and check results.
- **Remaining findings**: deferred candidates (location, reason, evidence) or review-only recommendations (location, proposed change, risk). If no edits were applied and no candidates remain, state why existing code was kept.
