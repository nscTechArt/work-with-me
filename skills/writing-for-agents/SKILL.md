---
name: writing-for-agents
description: Writing and evaluating documents for agents. Use when creating, editing, or evaluating skills, prompts, or AGENTS.md.
---

Reference for writing and evaluating any document an agent consumes: skills, prompts, `AGENTS.md`, or referenced docs.

For skill-specific mechanics (frontmatter, invocation choice, shared reference, and router skills), read [`SKILL-MECHANICS.md`](SKILL-MECHANICS.md). For living repository docs under `docs/`, `GLOSSARY.md`, or code pointers, call the Skill tool with "repo-docs".

## Two budgets

Every document and pointer spends one of two budgets:

- **Context load**: always-loaded material in the agent's window (`AGENTS.md` lines, skill descriptions), paying tokens and attention on every turn whether or not it fires.
- **Cognitive load**: what the human must remember to invoke or find. Do not minimize it blindly; spend it where human judgment matters, and remove it where it does not.

Material behind a pointer trades context load down to the pointer's line; material with no pointer relies entirely on cognitive load.

## Context pointers

A **context pointer** (skill description, `AGENTS.md` route) names out-of-context material and the distinct **branches** that trigger loading it. Wording, not the target file, governs firing reliability: if a required target misses, sharpen the wording first and inline only if sharpening fails.

Prune always-loaded pointers harder than body text:

- **Front-load the trigger**: put the primary trigger or leading word first.
- **One trigger per branch**: collapse synonyms and keep only distinct cases.
- **Omit body details**: leave explanations and summaries in the target file.

## Information hierarchy

Place **steps** (ordered actions) and **reference** (rules, definitions, facts) on three tiers by how immediately the agent needs them:

1. **In-file steps**: ordered actions the agent executes.
2. **In-file reference**: consulted on demand (a flat peer-set of rules is valid).
3. **Disclosed reference**: sibling or external files behind a context pointer, loaded only when triggered.

- **Progressive disclosure**: inline what every path needs and move branch-only material behind a pointer. Bulky in-file reference buries steps and makes adherence unreliable.
- **Co-location**: keep each concept's definition, rules, and caveats under one heading rather than scattering them across the file.
- **Sprawl**: excessive length thins attention even when every line is unique. Disclose reference behind pointers and split by branch or sequence so each path carries only what it needs.

## Steps and completion criteria

When a step's done-condition is loose or critical, shape its **completion criterion** on two axes:

- **Clarity**: a vague bound ("understanding reached") lets visible later steps pull the agent into **premature completion**. Defend in order: sharpen into a checkable bound first; only if the bound is irreducibly fuzzy and rushing is observed, split the sequence across a real context boundary (a hand-off or subagent dispatch; an inline call leaves later steps in context). Conversely, merging separate sequences exposes later steps and invites rushing.
- **Demand**: raise the bar to drive thorough work ("every modified model accounted for" beats "produce a change list"). Demand applies to flat reference too: a closing bar like "every rule applied" enforces exhaustiveness without steps.

## Wording

- **Leading words**: recruit compact pretrained concepts (_lesson_, _fog of war_, _tracer bullets_) instead of repeating multi-word phrasing (for example, "fast, deterministic, low-overhead" -> _tight_) or coining terms that lack priors. Shared across prompts, pointers, and body text, they anchor both recall and execution. Replace weak words that do not beat model defaults (_be thorough_) with sharper ones (_relentless_).
- **Positive framing**: prohibitions bring the forbidden behavior into context. State the target behavior positively ("write one-line comments"); reserve prohibitions for hard guardrails that cannot be phrased positively, paired with the positive target.

## Pruning

- **Single source of truth**: keep each rule in one place; duplication adds maintenance cost and inflates its weight.
- **Environment as source of truth**: leave cheap lookups (scripts, configs, directory layouts, `--help`) to the environment. Record only what it hides: unwritten conventions, rationale, and gotchas.
- **Relevance**: cut exposition, mislocated branches, and stale rules before they bury live instructions.
- **No-ops**: delete whole sentences the model already obeys by default. Treat this as empirical and model-relative: test by running the document, not by debate.
