---
name: make-it-so
description: Execute one settled ticket or standalone spec under .scratch/<slug>/ to a reviewed working-tree delivery.
disable-model-invocation: true
---

# Make It So

Execute one settled slice with fixed scope and cross-seam contracts, pausing under repository rules if `HEAD` breaks a premise.

## 1. Claim Target and Load Context

Select one target from the request (or `.scratch/` when unambiguous):

- **Ticket path** (`.scratch/<slug>/issues/<NN>-*.md`): confirm `Status: open` and all `Blocked by` tickets are `done`, or stop and report.
- **Directory or omitted path** (`.scratch/<slug>/`, or sole active slug): pick the lowest-numbered unblocked `Status: open` ticket, or `spec.md` if no `issues/` exist; ask if multiple slugs or no unblocked ticket remain.
- **Standalone spec** (`.scratch/<slug>/spec.md`, or an explicit path): proceed when no `issues/` exist for it, or stop and report.

Read the target, linked `spec.md` owning sections (or full standalone spec), upstream `Blocked by` delivered outputs, and enclosing `AGENTS.md` (or `CLAUDE.md`) with its routed docs for touched surfaces (or relevant `docs/` and `GLOSSARY.md` when absent). Inspect touched `HEAD` entry points, callers, and tests; dispatch a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context) only for broad unfamiliar caller lookups.

**Done when**: one unblocked target, its spec and upstream `Blocked by` outputs, routed standards, and touched `HEAD` entry points, callers, and tests are read.

## 2. Implement and Sync

Design local internals in code and implement the slice:

- Follow the repo's verification mode (`AGENTS.md` or `docs/testing.md`; fallback: red-green or cheapest reliable lock locally, or static cross-seam checks if maintainer-owned) and pause rules (fallback: broken premises, product trade-offs, compatibility departures, or destructive actions).
- Update `spec.md` only if an in-flight contract changes for open downstream tickets.
- Call the Skill tool with `"repo-docs"` whenever editing living docs (`docs/`, `GLOSSARY.md`, `AGENTS.md` routes, code pointers), and complete close-out doc sync for a standalone spec or final ticket under `.scratch/<slug>/` before Step 3.

## 3. Verify and Review

1. Run all permitted finish checks, and prepare a minimal runtime verification checklist when compile or runtime execution is maintainer-owned.
2. Call the Skill tool with `"code-review"` on the in-scope uncommitted changes against `HEAD`, passing the active ticket or spec and the raw check results from step 1.
3. Fix confirmed `Blocking` findings and repeat steps 1 and 2 as a re-review until none remain. Stop and escalate both sides' primary evidence to the maintainer if you dispute a `Blocking` finding or `Blocking` findings persist after two fix rounds.

## 4. Record State and Hand Off

- On a ticket, set `Status: done`, note any pending manual runtime check separately, and append delivered symbols, interfaces, and files.
- On a standalone spec or final ticket under `.scratch/<slug>/`, leave the draft directory in place and note it is ready to delete once the maintainer confirms verification.
- Leave all edits uncommitted for maintainer review.

Report changes, check results, any runtime checklist, deferred `Non-blocking` items, and the next unblocked ticket or close-out status.
