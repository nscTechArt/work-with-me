---
name: reclaim-code-entropy
description: Audit or remove obsolete code and redundant mirrors in a subsystem or lead.
disable-model-invocation: true
---

# Reclaim Code Entropy

Remove obsolete maintenance surfaces and redundant mirrors so fewer truths and contracts need to stay coherent.

## 1. Pin one target and mode

Pin one concrete subsystem, module, or lead (retired feature, config group, or dependency) from the request or current context. If none is clear or the request covers an entire repository, ask the user to pick one first.

Check `git status` to note unrelated dirty paths, and respect enclosing `AGENTS.md` (or `CLAUDE.md`), routed repo docs (including `docs/evidence-model.md` when present), and any declared compatibility boundaries (public API, wire, or persisted format).

Default to read-only **audit** unless the user asks to apply. When applying items from an audit in this session, confirm they still match the working tree and jump to Step 3.

## 2. Audit and verify usage

Stay read-only. Inspect the target (skipping generated, vendored, migration, and unrelated dirty files as cleanup targets) for:

- **Obsolete surfaces**: dead paths, expired flags, workarounds, config keys, fallbacks, stubs, unused dependencies, or test/doc-only residue.
- **Redundant mirrors**: synchronized duplicate state, caches, contracts, or forwarding-only wrappers.

For each lead, trace usage repository-wide (including dirty working-tree files, active configs, manifests, and dynamic entrypoints such as reflection, registries, DI, or serialization) and check for counter-evidence (load-bearing guards, intentional independence, teardown paths, or valid recorded rationales). Treat code outside declared compatibility boundaries as internal.

Classify each surviving lead (citing `file:line`):

- **Safe to cut**: confirmed unused, expired, or redundant with clear net reduction, a settled owner (for mirrors), and no boundary redesign. State the exact cut, ranked highest gain and lowest risk first.
- **Needs your call**: reachable capabilities, declared compatibility boundaries, edits to unrelated dirty paths, active boundary redesigns (recommend `/patch-or-fresh`), or high-value leads static inspection cannot settle (state what is unknown and the cheapest check).

In audit mode, stop here and report these sections concisely (omit empty ones, or say plainly if nothing qualifies).

## 3. Apply and verify (Apply mode only)

Edit only confirmed **Safe to cut** or user-approved items, leaving unapproved dirty paths untouched (if the user approves editing a dirty path, preserve their unrelated edits). Call the Skill tool with `"repo-docs"` when editing or deleting living docs (`docs/`, `GLOSSARY.md`, `AGENTS.md` routes, code pointers).

1. **Remove or collapse end to end**: delete obsolete code, configs, dependencies, behavior-specific tests, and stale docs with no compatibility shims, updating internal callers directly; collapse redundant mirrors directly onto their authoritative owner.
2. **Sweep residue**: search deleted symbols, strings, paths, config keys, and doc references repository-wide and clean missed residue (if a live dependency or unapproved dirty path surfaces, undo only that cut and move it to **Needs your call**).
3. **Verify and report**: run the narrowest fast checks for the edited scope permitted by repo rules (or check touched seams statically if none is available). If a check fails, fix genuine missed residue or undo only the offending cut and move it to **Needs your call**, then re-verify. Leave edits uncommitted and summarize what was removed, check results (or remaining runtime checks), and any untouched **Needs your call** items.
