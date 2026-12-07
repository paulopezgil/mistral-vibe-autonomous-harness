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

## Guardrails

The hooks enforce a simple rule set, so agents can work freely without surprises. Only humans merge PRs.

### Local work is free

Anything local is allowed — commits, branches, tests, builds, pushing feature branches, opening PRs. No permission pop-ups for day-to-day work.

### The harness itself is protected

Agents can't modify `.vibe/` or most of `.github/`. CI files under `.github/workflows/` are the one exception, so a fresh repo can set up its own automated checks.

### `main` and `dev` on GitHub are protected

Pushes that could move `main` or `dev` on the remote are denied outright. Merging, closing PRs or issues, and other remote changes always ask you first. Branch protection on GitHub is the backstop.

The exact rules live in `hooks/lib/guard.sh` and are covered by `hooks/tests/guard_test.sh`.

## Skills

- **`/init`** — run it once after installing (rerun it after updating `.vibe/`). It creates `docs/`, writes `AGENTS.md` (workflow + your project's commands and layout), and sets up `.gitignore`. It never commits.
- **`git`** — branches and PRs via `start-branch.sh`, `spawn-builder.sh`, `open-feature-pr.sh`.
- **`dev-loop`, `backend`, `database`, `frontend`** — project-type workflows.
- **`pr-summary`** — the 6-part PR body.
- **`wiki`** — keeps `docs/wiki/` current.

## Hooks

Small scripts Vibe runs automatically (wired up in `hooks.toml`):

- **`session-agent`** — on every model call, records which agent this session is running, so the guard knows which rules apply; forgotten again at session end.
- **`pre-tool-guard`** — before every file write or shell command, checks it against the [Guardrails](#guardrails): allow, deny, or ask you. If the guard itself fails, the call is denied (strict mode).

Test them with `bash hooks/tests/guard_test.sh`.

## Agents

- **`vibe` (default)** — the main agent you talk to: it plans and dispatches work.
- **`vibe --agent builder "..."`** — a builder with full local access; it codes test-first, opens PRs, never merges.
- **Read-only helpers** — `explore` (research), `reviewer` (checks PRs), `wiki` (keeps the memory current).

## Memory

`docs/wiki/` is the project's memory, so agents don't re-explore everything each session: a generated `repo-map.md` (structure map, correct by construction) plus curated topic pages with `path:line` citations. The `wiki` agent keeps it current; regenerate the map with `.vibe/skills/wiki/scripts/repo-map.sh`.

## Workflow

1. You ask for something ("implement issue #12").
2. The main agent writes a short plan into `docs/plans/` — **you approve it**.
3. It starts a builder in its own worktree (`.worktrees/`, branch from `dev`) via `spawn-builder.sh`; the builder codes test-first and opens a PR.
4. A reviewer agent double-checks the PR; if it fails, the builder fixes it (up to 2 tries), otherwise it comes back to you.
5. **You merge** the PR. Releases to `main` are always merged by a human and tagged.
