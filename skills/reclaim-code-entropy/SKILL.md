---
name: reclaim-code-entropy
description: Audit or end-to-end remove obsolete maintenance surfaces and redundant mirrors across a subsystem or repository.
disable-model-invocation: true
---

# Reclaim Code Entropy

Cut **code entropy** across a subsystem, lead, or repository, measured by fewer truths and contracts to keep coherent.

## 1. Lock Scope, Mode, and Boundaries

1. **Mode**: default to read-only **audit** unless the user asks to apply. When applying items from an audit in this session, confirm they still match the working tree and jump to Step 3.
2. **Slices**: pin the named subsystem, module, or lead (retired feature, config group, dependency) as the **slice**; for a repository-wide sweep, partition into module slices via `docs/architecture.md` or top-level layout (ask the user to prioritize if too wide).
3. **Boundaries**: check `git status` to note unrelated dirty paths. Read enclosing `AGENTS.md` (or `CLAUDE.md`), relevant `docs/` (including `docs/evidence-model.md` and `docs/product-scope.md` when present), `GLOSSARY.md`, and package, API, or config manifests to pin locked decisions, compatibility boundaries, and execution rules.
4. **Isolation**: for multi-slice or wide sweeps, dispatch Step 2 per slice to read-only sub-agents with **fresh context windows** (never forks inheriting parent context), passing Step 2 verbatim (do not assume external skill paths are readable), the assigned slice, boundary doc paths, and unrelated dirty paths. Otherwise run Step 2 inline.

## 2. Survey, Falsify, and Classify

Follow `docs/evidence-model.md` when present (otherwise verify every claim directly at `file:line`, falsify against counter-evidence, and treat anything unconfirmed statically as `Unresolved`).

Survey each assigned slice for two classes (excluding generated outputs, vendored code, historical migrations, and unrelated dirty paths as cleanup targets):

- **Obsolete surface**: dead paths, expired switches, config keys, or workarounds, unused fallbacks or dependencies, abandoned stubs, superseded compatibility branches, or test/doc/snapshot-only residue.
- **Redundant mirror**: synchronized duplicate state, caches, contracts, lifecycle flags, internal mechanisms, or forwarding-only wrappers.

For each lead:

1. **Trace reachability and usage** repository-wide (including all readers and writers on both sides for mirrors) across code, active configs, paths, wire or event strings, manifests, and dynamic entrypoints (reflection, registries, DI, serialization, lazy imports). Analyzer warnings and old notes are leads, not proof. In-repo search cannot rule out external callers or persisted data unless repo docs confirm no compatibility boundary applies.
2. **Falsify**: seek counter-evidence (load-bearing path, intentional independence, trust-boundary guard, surviving-path teardown). Verify recorded internal rationales against current code, derivation, or measurement; provisional or invalidated reasons do not hold, and a missing comment never proves a reachable workaround is expired. Drop leads that shift complexity without reducing truths or contracts.
3. **Classify**:
   - **`Direct cut`**: `Confirmed` unreachability, expiration, or redundancy with no surviving rationale, `Confirmed` net reduction, a smallest decisive check, no active boundary redesign, and a settled authoritative owner for any mirror.
   - **`Design handoff`**: confirmed entropy whose removal or collapse requires choosing a new owner or reshaping active module boundaries (recommend `/patch-or-fresh`, or a spec for multi-seam work).
   - **`Product decision`**: reachable user capability, confirmed product decision, or declared external, wire, API, or persisted compatibility boundary (requires user approval).
   - **`Unresolved`**: high-value lead unconfirmed statically (record unknown, inspected scope, impact, and cheapest check).

**Done when**: every slice is accounted for (zero `Direct cut` items is valid), every item carries `file:line` evidence after falsification, and every `Direct cut` names its exact cut and smallest decisive check.

## 3. Apply, Sweep, and Verify (Apply Mode Only)

Edit only `Confirmed` `Direct cut` or user-approved items; leave other buckets untouched. Pause on a `Product decision` only when remaining approved cuts depend on it. Call the Skill tool with `"repo-docs"` whenever editing or deleting living docs (`docs/`, `GLOSSARY.md`, `AGENTS.md` routes, code pointers).

1. **Baseline**: run a proportional baseline check first when local execution is permitted.
2. **Batch by ownership boundary**:
   - Delete obsolete surfaces end to end (code, config, dependencies, behavior-specific tests, stale docs), updating internal callers directly with no shims while keeping tests on surviving contracts.
   - Collapse redundant mirrors directly onto their authoritative owner, with no synchronization wrapper.
   - Run each batch's decisive check when permitted; on failure, separate load-bearing surface, incomplete cut, or red baseline, then finish the cut or revert only that batch.
3. **Residual sweep**: re-search all deleted symbols, strings, paths, config keys, dependencies, and doc references repository-wide and clear missed residue.
4. **Verify and review**: run broad gates and relevant static analyzers when permitted (otherwise verify touched seams statically and deliver a minimal remaining verification checklist). For cross-boundary or wide cuts, call the Skill tool with `"code-review"` against `HEAD` (excluding unrelated dirty paths), resolve `Blocking` findings (fix or revert the offending batch), re-verify affected checks when permitted, and re-run review until `Clean`. Leave edits uncommitted.

## 4. Report

List inspected slices (including empty ones), then:

- **Audit**: `Direct cut` items ranked highest net reduction and lowest risk first (using Step 2's fields), followed by `Design handoff`, `Product decision`, and `Unresolved` separately.
- **Apply**: removed surfaces or collapsed mirrors, reverted or reclassified batches (if any), any user-approved behavior or compatibility impact (confirm none if internal-only), verification and review results (or remaining verification checklist), and remaining untouched buckets.
