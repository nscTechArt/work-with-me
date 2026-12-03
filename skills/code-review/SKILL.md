---
name: code-review
description: Review uncommitted changes, commits, or branches for correctness, standards, and spec compliance.
---

# Code Review

Read-only review of a diff against a fixed point. Leave repository files untouched.

Follow `docs/evidence-model.md` when present (otherwise grade load-bearing claims `Confirmed` / `Inferred` / `Unresolved`, report uninspectable static material as `Uninspected gap`, and grade findings `Blocking` for wrong results, contract/order/lifetime defects, regressions, or scope violations, or `Non-blocking` for performance, maintainability, extensibility, or misreading risks).

## 1. Prepare inputs

Resolve the fixed point (`HEAD`, commit SHA, branch, or tag). If omitted and the working tree has changes, default to `HEAD`; otherwise ask. Confirm it resolves and the diff is non-empty.

- **Uncommitted (`HEAD`)**: `git diff HEAD` plus untracked files (`git ls-files -o --exclude-standard`) read in full; target is `HEAD`, the working tree, and those untracked files.
- **Committed range**: `git diff <fixed-point>...HEAD` and `git log <fixed-point>..HEAD --oneline`; target is `HEAD` (use `git show HEAD:<path>` for files with unrelated local edits).
- **Spec / ticket**: caller's path, or any diff-touched `.scratch/<feature>/` spec or ticket (include cited spec sections and judge strictly within ticket scope; skip the Spec pass and note "no spec provided" when absent).
- **Standards & contracts**: root `AGENTS.md` / `CLAUDE.md`, `docs/evidence-model.md`, touched `docs/architecture/*.md`, plus docs relevant to the diff's surface: `docs/product-scope.md` (scope/capabilities), coding-style docs, `GLOSSARY.md` (cross-module terms), and testing docs (when tests change).

## 2. Enter a clean context

When this session authored or discussed the diff, dispatch Steps 3 and 4 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context), passing this skill inline, the diff command, the reviewed-target rule, collected doc paths, and known coupled file paths. Otherwise run Steps 3 and 4 inline (noting when the author reviewed its own work).

## 3. Review

Run two separate passes over the reviewed target:

1. **Correctness & Standards**: check changed hunks for logic bugs, edge/error states, lifetime/ordering defects, caller regressions, architecture violations, and standards breaches. Search repository references to inspect real call sites for hunks changing cross-file contracts (public signatures, data layouts, wire formats, serialized schemas); check enclosing file and direct callers for internal hunks. Skip linter formatting and behavior-preserving refactors; consult the spec or ticket for intentional departures.
2. **Spec** (when present): check every requirement, contract, edge-state, and persistent-state rule in scope; report missing, partial, unrequested, or divergent behavior with spec/ticket quotes.

Falsify every candidate finding against the **reviewed target** (drop if disproved; narrow scope or lower severity if partially countered).

## 4. Report

Present `## Correctness & Standards` and `## Spec` separately without merging or reranking across axes. Within each section, order findings `Blocking`, `Non-blocking`, then `Unresolved` claims or `Uninspected gap` items, citing `file:line` and evidence (or unknown, inspected scope, impact, and cheapest check).

End with a one-line summary giving the count per axis and whether any `Blocking` finding remains.
