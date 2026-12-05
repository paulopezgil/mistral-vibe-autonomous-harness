---
name: pr-summary
description: >
  Loaded when opening or writing a pull request. The PR body is a fixed
  6-bullet structure so reviewers and the merge queue can scan it in seconds.
  Used by the Builder when opening a feature PR.
---

# PR Summary Skill

Every PR body has exactly six bullets, in this order. See `references/pr-body.md` for what each section must contain and examples.

1. **What** — one sentence: what this PR changes.
2. **Why** — the problem and the issue it closes (`Closes #<n>` at the bottom too).
3. **Files** — the files changed and why, grouped by area.
4. **Tests / evidence** — the checks that ran and their output (paste the relevant lines).
5. **Risks** — what could break, and what was checked.
6. **Rollback** — how to undo it (revert the squash commit, or the concrete steps).

## Rules

- Open the PR with `.vibe/skills/git/scripts/open-feature-pr.sh --title "<type>(<scope>): <subject> (#<issue>)" --summary "..." --evidence "..."`, and make `--summary` follow the 6-bullet structure.
- Evidence is real output, not "tests pass". "It should work" is not evidence.
- If a section is genuinely empty (e.g. no rollback beyond revert), say so in one line instead of omitting it.
