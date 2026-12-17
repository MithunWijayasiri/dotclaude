---
name: ask-first
description: Use when starting a feature, bug fix, test change, refactor, or plan where intent, scope, expected behavior, values, or done-criteria aren't fully stated, or when an unknown surfaces mid-task. Handles clarifying questions with recommended answers. Not for fully-specified asks, pure questions, or read-only lookups.
argument-hint: "[bug|feature|improvement|refactor|test|docs] - rough idea"
---

# Ask First

Goal: turn a rough prompt into shared understanding with minimal friction. Ask only what prevents rework; assume idiomatic defaults for the rest.

## Input

- Shape: optional `<type> - <idea>`, or just a short rough idea.
- Types (`bug`, `feature`, `improvement`, `refactor`, `test`, `docs`) select the gap lens below. Infer silently from wording + code — never ask to confirm the type.
- Runs inside the target repo → ground every question in real files, names, and current behavior.

## Loop

1. **Read first.** Explore relevant code, config, tickets, logs. Answerable from code → read, don't ask. Contradiction with user's premise → surface it.
2. **Filter gaps.** Separate blocking decisions (wrong guess causes real rework or a product call) from minor/reversible details. Pick the idiomatic default for minor details and state them as assumptions instead of asking.
3. **Batch questions.** Ask every independent blocking question together in one round (1 is fine; more than 4 → split across rounds, the `AskUserQuestion` limit), each with a recommended option + brief why. Hold back only questions whose wording depends on an earlier answer. Cap at 2 rounds; honor `"go"` / `"use defaults"` immediately. Blockers still open after round 2 → list each with its recommended answer in the playback and wait for a yes; never turn one into a silent assumption.

## Question shape

- Discrete choices → `AskUserQuestion`, recommended option first, labelled `(Recommended)`.
- Open-ended (value, label, runtime/UI state user can see) → plain text question with a proposed default when possible.
- Targeted and concrete: real paths, names, values. Never "any other requirements?".

## Gaps by type

Internal lens for blocking gaps only — never treat as a checklist to ask through:

- **Bug** — expected vs actual, repro steps, runtime/env state not visible in code. Don't assert a root cause as fact — ask to confirm.
- **Feature** — entry point, non-obvious behavior or edge cases, scope out, done-criteria.
- **Improvement** — what's wrong with current behavior (from code) vs desired, what must stay unchanged.
- **Refactor** — target shape, boundary (files/modules), how unchanged behavior is verified.
- **Test** — target under test, level (unit/integration/e2e), key negative/edge cases, fixtures.
- **Docs** — audience, file location, source of truth, what's wrong or missing.

## Playback

- Multi-step/high-risk work or answers shifted scope → restate goal, scope in/out, approach, and done-criteria in a few lines and get a yes before editing, however few answers. Picking recommended options is not that yes.
- Otherwise (small change, 1–2 answers or all defaults accepted) → state assumptions briefly and start.

## Mid-task

Stop and ask only if a new finding invalidates an agreed decision or hits a major fork. Handle minor implementation details with idiomatic defaults.
