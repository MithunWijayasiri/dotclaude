# Authoring SKILL.md

SKILL.md-specific rules. Read when creating/editing a skill. General compact-markdown style still applies on top.

## Goal

A skill buys **predictability** — a consistent process from a stochastic model. Judge every line by whether it changes behavior vs. the default.

## Align with the user first

Skill encodes the user's process, not the agent's assumptions. Before writing, ask until both share the same picture:

- Triggers — when should it fire, when not.
- Steps and order; what "done" looks like.
- Inputs, outputs, tools, sibling skills it routes to.
- Edge cases and hard rules.

Ask about each open gap with a recommended answer. Don't guess — a wrong assumption gets baked into every future run.

## Description field

The description does the invocation work — it decides when the skill fires, so it must make the model invoke the skill rather than answer from the description.

- Pattern: `Use when <triggers>. Handles <scope>.` plus optional `Not for <X> → <sibling>.` No identity sentence — that lives in the body.
- Triggers: user intents, action verbs, keywords, file types. Strongest trigger word first after `Use when`. Specific enough not to hijack unrelated prompts.
- One trigger per branch. Synonyms renaming the same branch are duplication.
- Target 20–35 words. Go over only for a needed `Not for` or routing clause.
- No how-it-works, steps, models/subagents, or answers. That belongs in the body.

## Triggering

- `disable-model-invocation: true` in frontmatter makes the skill manual-only — it cannot auto-trigger.
- On a manual-only skill, strip "never auto-trigger" prose (the flag enforces it) and don't mention the slash command — keep only scope, manual triggers, and sibling routing.

## Argument hint

- Add `argument-hint: "<what to pass>"` in frontmatter when the skill takes input after the slash command (path, ref, pasted text, ticket key). It shows in the slash menu.
- State the input plainly, with a default or `(optional)` where one exists. Skip skills that take no input.

## Progressive disclosure (the ladder)

- Inline what every branch needs; push behind a pointer (linked file) what only some branches reach.
- Co-location: keep a concept's definition, rules, and caveats under one heading — don't scatter them.

## Compaction caveat

Keep rationale/"why" lines — instructions perform better when the model understands why; strip genuine filler only.

## Self-check — failure modes

- **Premature completion** — a step ends before it's done. Sharpen the completion criterion; if still fuzzy, split post-completion steps into a later stage.
- **Duplication** — same meaning in two places. Costs tokens and inflates that meaning's apparent importance.
- **Sediment** — outdated lines that pile up because adding feels safe, removing feels risky. Prune deliberately.
- **Sprawl** — too long even when every line is live. Cure with the ladder: pointers + split by branch/sequence.
- **No-op** — a line the model already obeys by default. Cut it.
- **Missing gate** — step that deletes, pushes, overwrites, or writes externally (ticket, PR, message) with no approval ask right before it — an earlier clarifying step doesn't count. Add the ask.
- **Silent failure** — step that can fail (tool missing, command errors, ref not found) with no stated next action. State it.
- **Harness lock-in** — names a tool, model, connector, built-in agent, or per-OS command; harnesses swap these. State intent instead ("ask the user", "read-only subagent"). Keep work CLIs (`git`, `gh`), calls to the skill's own scripts, flags, and OS gotchas.
