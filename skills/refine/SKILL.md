---
name: refine
description: Simplify selected scope while preserving intended behavior, reusing repository patterns, and fixing verified in-scope bugs directly.
disable-model-invocation: true
---

# Refine

## 1. Resolve scope and baseline

Inspect `git status` and resolve the target in order:

1. **Explicit scope**: requested files, symbols, diff, commit or range, or named area (whole-repository refinement requires an explicit request).
2. **Conversation target**: concrete files, symbols, or changes already under discussion.
3. **Local changes**: combined unstaged, staged, and relevant untracked changes.
4. **HEAD**: latest commit.

Note the behavior and contracts to preserve (for a diff or commit, its intended post-change behavior).

If this session already authored, edited, or reasoned about the target, dispatch Step 2 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context), passing Step 2 inline, the scope, baseline, target files or diff, and known doc or paired paths; verify returned candidates against current files before editing. Otherwise run Step 2 inline (noting if fresh-context isolation was absent).

## 2. Find simplifications

Examine every file or symbol in scope in context with two passes:

- **Inward**: cut redundant state, indirection, branching, dead paths, obsolete comments, and repeated work or allocations while keeping meaningful wrappers.
- **Outward**: check the enclosing module and direct callers or callees for matching helpers, sibling patterns, and conventions (matching preconditions, early exits, errors, and lifecycles; keep distinct concepts separate). Run a concept-level repository search across sibling modules only when the scope adds a new shared helper or two or more non-trivial duplicate blocks.

Record any verified incidental bug observed while reading, with location and evidence. Return each candidate with location, proposed change, and any behavior uncertainty or decision risk.

**Done when**: every file or symbol in scope has been examined in context, and every new shared helper or repeated block has been checked against the repository.

## 3. Apply safe edits

Skip editing on review-only requests. Otherwise keep edits strictly in scope (preserving unrelated local edits) and decision-safe (no unresolved product, contract, compatibility, or API choices):

- **Simplifications**: apply when behavior equivalence holds across inputs, error paths, ordering, and lifecycles (backed by code tracing and permitted checks) and the edit removes more complexity than it adds; defer on uncertainty (reflection, serialization, ABI, hidden callers, or unclear intent).
- **Verified bugs**: fix directly when both defect and fix are unambiguous.

## 4. Verify and report

After edits, run the smallest permitted checks and re-check the diff against scope and unrelated local changes. Report:

- **Applied changes** (when edited): simplifications and why, in-scope bug fixes separately with behavior changes, and check results.
- **Remaining findings**: deferred candidates (reason, location, evidence), or key reasons to keep existing code if none remain.
