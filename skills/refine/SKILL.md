---
name: refine
description: Simplify selected scope locally while preserving intended behavior.
disable-model-invocation: true
---

# Refine

Work directly in the current session without spawning sub-agents.

## 1. Pin scope

Pick the first matching target (run `git status` only when needed for local changes, commits, or `HEAD`):

1. **Explicit scope**: requested files, symbols, diff, commit or range, or named area.
2. **Conversation target**: concrete files, symbols, or changes already under discussion.
3. **Local changes**: unstaged, staged, and relevant untracked changes.
4. **HEAD**: latest commit.

For diffs, local changes, or commits, preserve post-change behavior and touch only the changed and directly coupled code within the target files, leaving unrelated local edits intact.

## 2. Simplify locally

Read the target code in its enclosing function or file. Cut clear local bloat: redundant state, indirection, branching, dead paths, obsolete comments, and repeated work or allocations.

Search outside the target files only when the scope adds a standalone helper or repeated non-trivial block that may already exist; reuse an existing helper only when preconditions and lifecycles match.

Apply edits directly (skip editing on review-only requests) when net complexity drops and behavior equivalence is clear from local context; fix any unambiguous in-scope bug spotted while reading. Defer anything needing cross-file proof (callers outside the target files, reflection, serialization, ABI) or a product, contract, or API decision.

## 3. Verify and report

After editing, confirm the diff stays in scope and run the narrowest fast check permitted by repo rules (or a static seam check on touched code if none is available).

If nothing warrants changing, say so in one sentence. Otherwise report concisely:

- **Applied** (or **Recommended** when review-only): simplifications with rationale, any bug fix separately with behavior impact, and check results (when edited).
- **Deferred** (omit if none): location and reason for each deferred candidate.
