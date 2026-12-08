---
name: wiki
description: >
  Loaded when the agent needs the project knowledge base: reading
  .vibe/knowledge/wiki/ before exploring, maintaining its pages, or regenerating
  the deterministic repository map. Used by the Wiki subagent to keep
  .vibe/knowledge/wiki/ current, by Explore to orient before searching, and by
  Builder to refresh the map after changing source files.
---

# Wiki Skill

The project knowledge base is `.vibe/knowledge/wiki/` (under `.vibe/knowledge/`, which may hold other knowledge types later): a small, curated wiki that agents read instead of re-exploring the whole codebase. `.vibe/knowledge/` is the one subtree of `.vibe/` that every agent may write; the rest of `.vibe/` stays sealed by the pre-tool guard. Commit the pages (some projects .gitignore parts of `.vibe/`; never ignore `.vibe/knowledge/`). Two layers:

- **`repo-map.md`** — deterministic, machine-generated map of the repo (every source file with its key symbols). True by construction at the commit it was generated from. Never edit by hand; regenerate.
- **`index.md` + topic pages** — LLM-curated prose: architecture, conventions, gotchas, with `path:line` citations and a per-page "verified at" stamp. Maintained by the Wiki subagent.

| Task | Reference file | Script |
|------|-----------------|--------|
| Know the wiki layout and citation rules | `references/layout.md` | (none) |
| Orient in the codebase before searching | `references/repo-map.md` | `scripts/repo-map.sh` (read-only use) |
| Regenerate the repository map | `references/repo-map.md` | `scripts/repo-map.sh` |
| Apply drift findings / update pages after a PR / lint | `references/maintenance.md` | (none) |

## Before you start

1. **Exploring?** Read `.vibe/knowledge/wiki/repo-map.md`, then `.vibe/knowledge/wiki/index.md`, then the topic pages for your area. Only then search the code. Verify every knowledge claim against the code before relying on it.
2. **Regenerating the map?** Run `scripts/repo-map.sh` from the project root (`.vibe/skills/wiki/scripts/repo-map.sh`). Run it after branching and whenever source files change.
3. **Maintaining pages?** Read `references/maintenance.md` first. Only the Wiki subagent curates prose pages; the Builder regenerates the map for files it changed and reports them for the Wiki subagent to document.

## Conventions

- Every factual claim in a wiki page cites `path/to/file.ext:LINE` (or `:START-END`).
- Every page ends with `Verified at <short-sha> (<YYYY-MM-DD>).`
- On conflict, the code wins; record both locations.
- `repo-map.md` is generated: do not hand-edit it.

See the reference files for details.
