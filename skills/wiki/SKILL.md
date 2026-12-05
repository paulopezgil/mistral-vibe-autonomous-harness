---
name: wiki
description: >
  Loaded when the agent needs the project wiki: reading docs/wiki/ before
  exploring, maintaining wiki pages, or regenerating the deterministic
  repository map. Used by the Wiki subagent to keep docs/wiki/ current, by
  Explore to orient before searching, and by Builder to refresh the map and
  update pages for files it changed.
---

# Wiki Skill

The project wiki is `docs/wiki/`: a small, curated knowledge base that agents read instead of re-exploring the whole codebase. Two layers:

- **`repo-map.md`** — deterministic, machine-generated map of the repo (every source file with its key symbols). True by construction at the commit it was generated from. Never edit by hand; regenerate.
- **`index.md` + topic pages** — LLM-curated prose: architecture, conventions, gotchas, with `path:line` citations and a per-page "verified at" stamp. Maintained by the Wiki subagent.

| Task | Reference file | Script |
|------|-----------------|--------|
| Know the wiki layout and citation rules | `references/layout.md` | (none) |
| Orient in the codebase before searching | `references/repo-map.md` | `scripts/repo-map.sh` (read-only use) |
| Regenerate the repository map | `references/repo-map.md` | `scripts/repo-map.sh` |
| Apply drift findings / update pages after a PR / lint | `references/maintenance.md` | (none) |

## Before you start

1. **Exploring?** Read `docs/wiki/repo-map.md`, then `docs/wiki/index.md`, then the topic pages for your area. Only then search the code. Verify every wiki claim against the code before relying on it.
2. **Regenerating the map?** Run `scripts/repo-map.sh` from the project root (`.vibe/skills/wiki/scripts/repo-map.sh`). Run it after branching and whenever source files change.
3. **Maintaining pages?** Read `references/maintenance.md` first. Only the Wiki subagent curates prose pages; the Builder updates the pages for files it changed in its own PR.

## Conventions

- Every factual claim in a wiki page cites `path/to/file.ext:LINE` (or `:START-END`).
- Every page ends with `Verified at <short-sha> (<YYYY-MM-DD>).`
- On conflict, the code wins; record both locations.
- `repo-map.md` is generated: do not hand-edit it.

See the reference files for details.
