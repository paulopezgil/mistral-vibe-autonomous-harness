# Wiki maintenance

The wiki rots unless someone owns it. The loop:

## 1. Research phase (before builders start)

1. Explore subagents read the wiki first, verify claims against the code, and report **drift** in their digest: claims missing from the wiki, or wiki-says-X / code-says-Y with both `path:line`.
2. The default agent consolidates the drift reports and spawns **one Wiki subagent** with the list.
3. The Wiki subagent updates only the affected pages, refreshes their `Verified at` stamps, and updates `index.md` if pages were added or removed.
4. The default agent bundles the wiki diff with the plan at the human approval gate. No builder starts before the gate.

## 2. Per PR

- The Builder updates the wiki pages for the source files it changed, in the same PR (docs-as-code: the PR review covers the wiki too).
- The Builder regenerates `repo-map.md` (`scripts/repo-map.sh`) when it added, removed or renamed source files.

## 3. Lint (each gate, or on a schedule)

The Wiki subagent runs the lint pass and reports:

- **Stale stamps:** pages whose `Verified at` commit is older than the last commit touching the files they describe (`git log -1 --format=%h -- <path>`).
- **Contradictions:** two pages claiming different things about the same `path:line`.
- **Orphans:** pages not linked from `index.md`; index links to missing pages.
- **Broken citations:** cited `path:line` no longer exists (file renamed/deleted).

Fix order: broken citations and contradictions first, then stale stamps, then orphans.

## Rules of thumb

- Delta updates only: touch the pages a change actually affects; don't rewrite the wiki wholesale.
- One claim, one citation. If a claim needs more than a line of code to back it, cite the range.
- When in doubt, cite the code and say what you couldn't confirm.
