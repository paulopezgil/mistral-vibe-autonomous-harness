# Mistral Vibe Autonomous Harness

A drop-in `.vibe/` folder for Mistral Vibe: agents work without constant permission pop-ups, and a guard hook keeps them safe — free rein locally, a human nod only for anything that touches the remote.

## Install

```bash
cd my-project
git clone --depth 1 -b dev https://github.com/paulopezgil/mistral-vibe-autonomous-harness .vibe
rm -rf .vibe/.git
```

To keep `.vibe/` out of your repo (your own local setup, nothing committed):

```bash
echo '.vibe/' >> .gitignore
```

Then run `vibe` in the project root and trust the folder once. New empty project with no git repo yet? Run `.vibe/skills/init/scripts/new-project.sh` once to create `main` + `dev`.

To update `.vibe/` to the latest template, re-clone over it and rerun `/init`:

```bash
rm -rf .vibe
git clone --depth 1 -b dev https://github.com/paulopezgil/mistral-vibe-autonomous-harness .vibe
rm -rf .vibe/.git
# then in vibe: /init
```

## What's inside

- **`/init` command** — run it once after installing. It creates `docs/`, writes `AGENTS.md` (workflow + your project's commands and layout), and sets up `.gitignore`. Rerun it any time after updating `.vibe/`; it never commits.
- **Hooks** — two small scripts Vibe runs automatically: one remembers which agent is active, one checks every file write and shell command against the rules in `hooks/lib/guard.sh`. See [Guardrails](#guardrails) below. Test them with `bash hooks/tests/guard_test.sh`.
- **Agents** — `vibe` with no flag is the main agent: it plans, and dispatches work. `vibe --agent builder "..."` runs a builder (full local access, opens PRs, never merges). Read-only helpers: `explore` (research), `reviewer` (checks PRs), `wiki` (keeps `docs/wiki/` up to date).
- **Wiki** — `docs/wiki/` is the project's memory so agents don't re-explore everything each session: a generated `repo-map.md` (structure map) plus curated topic pages with `path:line` citations. The `wiki` agent keeps it current; `docs/wiki/repo-map.md` regenerates with `.vibe/skills/wiki/scripts/repo-map.sh`.
- **Skills** — `init`, `git` (branches/PRs via `start-branch.sh`, `spawn-builder.sh`, `open-feature-pr.sh`), `dev-loop`, `backend`, `database`, `frontend`, `pr-summary` (the 6-part PR body), `wiki`.

## Guardrails

The hooks enforce a simple rule set, so agents can work freely without surprises:

- **Anything local is allowed** — commits, branches, tests, pushing feature branches, opening PRs.
- **The harness itself is protected** — agents can't modify `.vibe/` or most of `.github/` (CI files under `.github/workflows/` are excepted, so a fresh repo can set up its own checks).
- **`main` and `dev` on GitHub are protected** — pushes that could move them remotely are denied; merging, closing PRs/issues, and other remote changes always ask you first.

Only humans merge PRs. The exact rules live in `hooks/lib/guard.sh` and are covered by `hooks/tests/guard_test.sh`.

## Workflow

1. You ask for something ("implement issue #12").
2. The main agent writes a short plan into `docs/plans/` — **you approve it**.
3. It starts a builder in its own worktree (`.worktrees/`, branch from `dev`) via `spawn-builder.sh`; the builder codes test-first and opens a PR.
4. A reviewer agent double-checks the PR; if it fails, the builder fixes it (up to 2 tries), otherwise it comes back to you.
5. **You merge** the PR. Releases to `main` are always merged by a human and tagged.
