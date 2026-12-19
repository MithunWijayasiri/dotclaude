# Skills

Reusable task workflows. A skill loads on demand when the task matches its description. Install steps are in the [root README](../README.md).

- **compact-markdown** — telegraphic markdown for AI-facing docs. Strips filler, keeps code, examples, and concrete detail. The result stays readable for people.
- **ask-first** — ask clarifying questions before acting instead of guessing. Works out the task type (feature, bug, improvement, refactor, test, or docs), reads the code, then keeps asking until you and Claude agree on what to build.
- **handoff-session** — hand the whole session over: state, decisions, blockers, next steps. Drops detail that no longer matters.
- **offload-task** — write one stuck problem into a standalone brief for a fresh session: goal, failing behaviour, repro, and every attempt with its result, whether a code change or a manual check.
- **claude-project-rules** — author `.claude/rules/*.md`. Covers `paths:` scoping, lazy-load against always-on, symlinked shared rules, exclusions, and when to use a rule instead of CLAUDE.md or a skill.
- **html-landing-page** — design a distinctive static landing page with the `frontend-design` skill. Plan palette, type, and one signature element before any HTML, and never ship the AI-default look. Manual: run it with `/html-landing-page`.
- **git-merge** — merge a branch into yours without losing local unstaged work. A recon script maps the conflicts first. Claude then resolves each one and runs the repo's own checks to catch changes git merged without a conflict but wrongly.
- **git-worktree** — create, switch to, or remove a git worktree with `node_modules` junctioned and `.env` copied, so it runs without a reinstall. Reports a lockfile mismatch instead of linking anyway. Windows and PowerShell only.
- **empty-commit** — push an empty commit to re-run CI on the current branch when a pipeline failed on something unrelated. Refuses to run with staged files, on the default branch, or without an upstream. Manual: run it with `/empty-commit`.
- **zoom-out** — map an unfamiliar code area before touching it: purpose, flow, callers, boundaries, risks, and the questions the codebase does not answer. Claude edits nothing and runs no mutating command until the map is done. Manual: run it with `/zoom-out`.
- **skill-audit** — audit an existing skill and report findings before editing: outdated references, conflicts with CLAUDE.md or rules, trigger collisions, missing approval gates, and a new description tested against sample prompts. Edits only what you approve. Manual: run it with `/skill-audit`.
- **github-issue-creator** — turn raw notes, error logs, dictation, or screenshots into a GitHub issue. Follows the repo's issue templates and labels, shows the draft in chat, and creates it with `gh` only after you approve. Edits keep images and manual changes already in the body.
- **readme-craft** — scaffold or restyle a README: centered icon header, badges from one source (shieldcn.dev or shields.io) without vanity or duplicate badges, and GitHub markdown patterns such as admonitions, collapsibles, diagrams, and tables.
- **visualize-it** — explain a concept, feature, problem, or piece of code as a visual page. Picks diagrams, charts, tables, and interactive or animated sections to fit the topic. The page is a Claude artifact when Claude can publish one, otherwise a standalone HTML file in the current folder. Manual: run it with `/visualize-it`.
- **study-notes** — turn a syllabus, course PDF, markdown file, or link into study notes. Builds an outline per chapter and learning objective, then fills notes chapter by chapter, using only what the source says, and checks them against the source at the end. Writes to Notion, an Obsidian vault, or a plain markdown file. Manual: run it with `/study-notes`.
- **orchestrate** — run a large multi-file change as staged work: Claude surveys and plans, subagents on a cheaper model do the edits, and Claude reviews every stage's diff itself before the next one starts. Says so and works inline when the task is too small to pay off. Manual: run it with `/orchestrate`.
- **svg-craft** — create or polish SVG art: scenes, abstract backdrops, illustrations, animated SVG. Renders the SVG in headless Chrome before and after each change, layers depth and light, keeps every element clear of the focal object, and animates with calm, seamless CSS loops. An abstract piece stays abstract.
- **fuckingwebsite** — build a cheat sheet, checklist, field guide, quick-reference page, or pocket calculator as one offline HTML file for your phone. Puts the numbers and steps first, fits the styling to where the page is used, and never ships the AI-default look. Facts come from you, your files, or a lookup, never invented. Checklist state saves in `localStorage`, and the page stays usable when fonts and Tailwind can't load offline.

## Deprecated

`deprecated/` holds retired skills for reference. The release zip leaves them out.

- `humanize` — remove AI writing patterns from prose. Replaced by [`unslop`](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md) by poteto, which is simpler, better, and maintained.
- `pr-review` — review a PR, branch, or diff for defects. Replaced by Claude Code's built-in code review. The skill's diff handling used too many tokens, and the built-in review handles diffs better.
