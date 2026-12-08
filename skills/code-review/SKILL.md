---
name: code-review
description: Read-only code audit for defects, contract regressions, and spec drift. Use when reviewing uncommitted changes, commits, or branches, or before handing off a ticket or spec delivery.
---

# Code Review

Independent, static read-only first-pass audit of landed code changes; does not replace builds, tests, or human sign-off.

## 1. Pin Target and Isolate

Resolve the audited target:

- **Working tree (`HEAD`)**: default when uncommitted changes exist and no target is given. Audit all uncommitted changes plus untracked files read in full.
- **Committed target (commit, branch, tag, or range)**: resolve the exact diff and target revision. Whenever the target revision differs from `HEAD` or local edits exist, read files and search callers against that revision (`git show`, `git grep`) rather than the working tree.
- Stop and ask if the target, base, or diff direction is ambiguous, or if no changed or untracked files exist.

Collect grounding references for the diff:

- **Spec or ticket**: caller-provided path (plus its linked `spec.md` when auditing a ticket), or any diff-touched `.scratch/<slug>/` spec or ticket.
- **Repository rules and contracts**: root and enclosing `AGENTS.md` (or `CLAUDE.md`), plus `docs/evidence-model.md` and `docs/product-scope.md` when present.

When this session authored, edited, or reasoned through the changes, dispatch Step 2 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context), passing Step 2 inline (do not assume the sub-agent can read skill files outside the repository), the resolved target and revision read rule, and the collected grounding paths, omitting prior chat reasoning and conclusions. If fresh sub-agent dispatch is unavailable for those changes, run Step 2 inline and note the missing isolation in the Verdict; otherwise run Step 2 inline.

## 2. Audit Code, Contracts, and Spec

Inspect code statically without modifying repository files or running builds or tests. Follow `docs/evidence-model.md` when present (otherwise verify every load-bearing claim directly in the audited target, falsify every candidate finding against the strongest counter-evidence before keeping it, and separate settled findings from unsettled unknowns).

Read changed code in full enclosing context rather than isolated hunks, and audit three surfaces:

1. **Behavior and invariants**: logic bugs, broken control flow, edge and error states, resource lifetime, ordering, concurrency, and state-transition defects introduced or exposed by the diff.
2. **Callers and repository contracts**: for every changed public signature, data layout, serialized format, config key, or cross-module seam, search and inspect real callers and consumers across the repository; verify compliance with the collected rules and any `AGENTS.md`-routed `docs/` or `GLOSSARY.md` entries the diff touches.
3. **Spec fidelity (when a spec or ticket is in scope)**: verify every in-scope requirement, contract, edge state, and persistence rule against the code; flag **spec drift** (missing, partial, divergent, or out-of-scope behavior).

After falsification, classify surviving findings and unsettled gaps (leave style preferences and behavior-preserving refactors to cleanup work):

- **Blocking**: wrong behavior or regression; broken contract, lifetime, order, or invariant; product-scope breach; or spec drift. Must be fixed before handoff or merge. Record `file:line`, what breaks (quoting the violated contract, requirement, or scope boundary when applicable), and primary evidence.
- **Non-blocking**: behavior stays correct, with a concrete performance, operational, or misreading risk. Record `file:line`, the concrete risk, and primary evidence.
- **Unresolved / Uninspected gap**: any load-bearing claim static inspection could not settle (execution-dependent behavior, build or runtime checks, or inaccessible external sources). Record what is unknown, inspected scope, impact, and the cheapest check to settle it.

**Done when**: every changed file has been read in enclosing context, every changed seam has been checked against real callers and touched contracts, every in-scope spec rule (when present) has been verified, every finding has survived falsification with `file:line` evidence, and every unsettled load-bearing unknown is recorded as a gap.

## 3. Deliver the Audit Report

If Step 2 ran in a sub-agent, preserve its findings and severities intact; record any parent-session disagreement separately with primary evidence.

Deliver a concise, verdict-first report (reply in the user's language when invoked directly, or return it to the calling workflow):

- **Verdict**: `Clean` (zero `Blocking` findings) or `Blocking issues found`, with counts per category, the audited target, the spec or ticket path (or `no spec in scope`), and any missing-isolation caveat.
- List only non-empty sections below the Verdict in order using Step 2's fields: **Blocking** (ordered by impact), **Non-blocking**, and **Unresolved / Uninspected gaps**.
