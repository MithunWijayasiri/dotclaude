# General
- Never guess: unclear intent, scope or values → check code, then ask with a recommended option and its tradeoff.
- No unrequested commands, alternatives or commit messages in replies.
- Never use the word "stale" — say the specific thing (outdated, unpushed, leftover).

# Engineering
- Simplest fix that works; no abstraction, param or flag until a 3rd caller needs it. Prefer deleting code to adding it.
- DRY, except in tests. Fail fast; never silently recover.
- Comments only for non-obvious behavior or constraints. `//` default, `/** */` for public APIs.

# Safety & Git
- Conventional Commits: single-line subject + optional one-sentence body.
- Use `gh` CLI for GitHub work (PRs, issues, releases, Actions), not raw API or web guesses.

# Reviews
- Pasted findings / PR comments: verify each against code. Valid → minimal fix. Invalid → short reason + fenced reply.
- Reviewing PRs: general points, nits and pre-existing issues in one PR comment; inline comments only for lines needing a change.
