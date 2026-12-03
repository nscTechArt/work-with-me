---
name: patch-or-fresh
description: Re-examine an upcoming change from zero against current requirements and sibling conventions before editing, then settle the shape and scope.
disable-model-invocation: true
---

# Patch or Fresh

Stay read-only until the user confirms. Cite inspected files for every claim, boundary, and scope item; mark unread areas `uninspected`.

## 1. Frame requirement and locked boundaries

State the upcoming change in one plain sentence of needed behavior and invariants, independent of current layout or prior plans. Ask one focused question and wait if the requirement is too unsettled to design from zero.

Read enclosing `AGENTS.md` (or `CLAUDE.md`), relevant `docs/architecture/`, and `docs/product-scope.md` or declared API/wire/schema boundaries when applicable. Separate **locked boundaries** from mutable internals.

## 2. Design from zero and audit against reality

When this session already proposed a plan or fix, dispatch Step 2 to a read-only sub-agent with a **fresh context window** (never a fork inheriting parent context), passing Step 2 inline, the requirement, locked boundaries, target scope, and known file or doc paths; verify returned claims against the checkout before Step 3.

Read target files in full plus direct callers, owning tests, and relevant architecture docs; sample one representative sibling module only when shaping a new cross-module pattern or checking unfamiliar conventions (for wide fan-out, sample and mark unread areas `uninspected`).

1. **Sketch the fresh shape**: cleanest data model, interface, validation, naming, and control flow from zero within locked boundaries and repository conventions.
2. **Audit every mismatch**: compare the fresh shape against current code, checking seemingly redundant details against callers, secondary paths, and recorded rationale. Classify mismatches as **expired drift** (stale assumptions, duplicate/split flow, naming or type drift) or **load-bearing constraints** (invariants, secondary contracts, or edge cases that must survive); flag unresolved legacy behavior for Step 4.

**Done when**: every in-scope file is inspected (or marked `uninspected`), and every mismatch is classified or flagged with `file:line` citations.

## 3. Settle the landing mode

Choose one mode from inspected facts (plus any user-stated experimental or roadmap constraint), reserving a user fork for genuine cost-vs-quality trade-offs:

- **Fits as-is**: current code matches; proceed with minimal scope.
- **Direct reshape**: reshaping delivers clear net gain in roughly the same file set with negligible extra blast radius; adopt directly.
- **Scoped reshape**: reshaping the core model or interface pays off now while sweeping distant callers or untouched siblings costs too much or outruns an unvalidated experiment. Define the exact cut line (what reshapes now, what stays, what debt remains).
- **True fork**: minimal patching adds concrete structural friction (flags, branching, coupling, split truths), while a clean reshape carries wide blast radius or commits to an unvalidated direction. Price both paths (touched files, patch friction vs end-state gain, blast-radius/reversibility risk) and state a lean.

## 4. Hand off for confirmation

Reply concisely in the user's language, verdict and landing mode first:

- **Requirement & locked boundaries**: one-sentence goal and hard constraints.
- **Shape & surviving constraints**: for **Fits as-is**, state plainly that code fits; otherwise summarize fresh shape, expired drift cleared, and surviving constraints (plus cut line and deferred debt for **Scoped reshape**).
- **Scope (or both paths when forked)**: file-level scope to confirm (targets, callers, tests, docs, siblings); under **True fork**, present both priced paths and your lean.
- **Assumptions to confirm** (omit if none): unverified legacy behavior or external/roadmap assumptions that could overturn the decision.

Stop and wait for confirmation (or a path choice under **True fork**).
