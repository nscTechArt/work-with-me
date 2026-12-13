# Skill mechanics

Skill-specific rules supplementing [`SKILL.md`](SKILL.md).

## Frontmatter

Quote any YAML frontmatter `description` containing `": "` (unquoted `": "` breaks strict parsers).

## Invocation

- **Model-invoked** (omit `disable-model-invocation`): permanent context load; reachable by the user, the agent, and other skills. Write a trigger-focused `description` following the pointer rules in [`SKILL.md`](SKILL.md).
- **User-invoked** (`disable-model-invocation: true`): zero context load, spends cognitive load; invoked only by the user (invisible to agents and other skills). Write a one-line human-facing `description` without trigger lists.

Default to user-invoked; pick model-invoked only when autonomous agent reach or cross-skill invocation is required.

## Shared reference

- For model-invoked callers or autonomous agent reach, put shared reference in an all-reference model-invoked skill.
- For user-invoked skills (which cannot call each other), put shared reference in a plain file outside the skill system.

## Splitting and router skills

- **Split by invocation**: extract a new model-invoked skill only when a distinct trigger or cross-skill reach justifies permanent context load.
- **Router skill**: when user-invoked skills outgrow human recall, add one user-invoked skill listing when to reach for each (it can only suggest them, never invoke them).
