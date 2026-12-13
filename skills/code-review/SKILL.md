---
name: code-review
description: Read-only code audit for defects, contract regressions, and spec drift. Use when reviewing uncommitted changes, commits, or branches, or before handing off a ticket or spec delivery.
---

# Code Review

Independent, static read-only first-pass audit of landed code changes; build and test execution remain with the caller or repository verification step.

## 1. Pin Target and Isolate

Resolve the audited target, skipping generated, vendored, lock, and binary or metadata files:

- **Working tree (`HEAD`)**: default when uncommitted changes exist and no target is given. Include in-scope uncommitted changes and relevant untracked code or doc files; exclude unrelated dirty paths and non-target `.scratch/` drafts.
- **Committed target (commit, branch, tag, or range)**: resolve the exact diff and target revision. Whenever the target revision differs from `HEAD` or local edits exist, read files and search callers against that revision (`git show`, `git grep`) rather than the working tree.
- **Re-review**: pin the prior `Blocking` findings and the fix diff.
- Stop and ask if the target, base, diff direction, or working-tree scope is ambiguous, or if no in-scope changes remain.

Collect grounding inputs:

- **Spec or ticket**: caller-provided path (plus its linked `spec.md` for a ticket), any diff-touched `.scratch/<slug>/` spec or ticket, or the sole active `.scratch/<slug>/` spec or ticket matching working-tree edits.
- **Repository rules and contracts**: root and enclosing `AGENTS.md` (or `CLAUDE.md`), plus `docs/evidence-model.md` and `docs/product-scope.md` when present.
- **Verification facts (when checks ran)**: exact build, lint, or test commands executed on this state and their raw pass/fail results.

When this session authored, edited, or reasoned through the changes, dispatch Step 2 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context), passing Step 2 inline (do not assume the sub-agent can read skill files outside the repository), the resolved target (with any revision read rule or prior `Blocking` list), grounding paths, and verification facts, omitting all prior chat reasoning and conclusions. If fresh sub-agent dispatch is unavailable, run Step 2 inline and note the missing isolation in the Verdict; otherwise run Step 2 inline.

## 2. Audit Code, Contracts, and Spec

Stay read-only and static (no file edits, builds, or tests). Follow `docs/evidence-model.md` when present for evidence grading, falsification, and gap reporting; otherwise verify every load-bearing claim directly in the audited target, falsify every candidate finding against the strongest counter-evidence, and separate settled findings from unknowns.

Read changed code in enclosing context rather than isolated hunks; on large diffs, prioritize behavior, contracts, and cross-module seams and record any skipped scope. On a re-review, verify each prior `Blocking` fix and audit the fix diff and its touched seams for regressions. Audit three surfaces:

1. **Behavior and invariants**: logic bugs, broken control flow, edge and error states, resource lifetime, ordering, concurrency, and state-transition defects introduced or exposed by the diff.
2. **Callers and repository contracts**: for every changed public signature, data layout, serialized format, config key, or cross-module seam, search and inspect real callers and consumers across the repository; verify compliance with collected rules and any `AGENTS.md`-routed `docs/` or `GLOSSARY.md` entries the diff touches.
3. **Spec fidelity (when a spec or ticket is in scope)**: verify every in-scope requirement, contract, edge state, and persistence rule against the code; flag **spec drift** (missing, partial, divergent, or out-of-scope behavior).

After falsification, classify surviving findings and gaps (leave style preferences and behavior-preserving refactors to cleanup work):

- **Blocking**: wrong behavior or regression; broken contract, lifetime, order, or invariant; product-scope breach; or spec drift. Must be fixed before handoff or merge. Record `file:line`, what breaks (quoting the violated contract, requirement, or scope boundary when applicable), and primary evidence.
- **Non-blocking**: behavior stays correct, with a concrete performance, operational, or misreading risk. Record `file:line`, the concrete risk, and primary evidence.
- **Unresolved / Uninspected gap**: any specific load-bearing claim static inspection and provided verification facts cannot settle (for example, an uncovered runtime edge case, external contract, or uninspected diff slice; omit routine build or test checks already covered by caller verification). Record what is unknown, inspected scope, impact, and the cheapest check to settle it.

**Done when**: every in-scope file (or prioritized seams on a large diff, with skipped scope named) has been read in enclosing context, every changed seam has been checked against real callers and touched contracts, every in-scope spec rule (when present) has been verified, every finding has survived falsification with `file:line` evidence, and every unsettled load-bearing unknown is recorded as a gap.

## 3. Deliver the Audit Report

If Step 2 ran in a sub-agent, preserve its findings and severities intact; record any parent-session disagreement separately with primary evidence.

Deliver a concise, verdict-first report (reply in the user's language when invoked directly, or return it to the calling workflow):

- **Verdict**: `Clean` (zero `Blocking` findings) or `Blocking issues found`, with counts per category, the audited target (and any excluded or uninspected scope), the spec or ticket path (or `no spec in scope`), and any missing-isolation caveat.
- List only non-empty sections below the Verdict in order using Step 2's fields: **Blocking** (ordered by impact), **Non-blocking**, and **Unresolved / Uninspected gaps**.
