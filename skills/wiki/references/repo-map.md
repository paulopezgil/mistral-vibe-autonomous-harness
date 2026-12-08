# Repository map (repo-map.md)

`.vibe/knowledge/wiki/repo-map.md` is a **deterministic** map of the repository: one block per source file listing its key symbols with line numbers, ranked by importance, truncated to a character budget. It answers "what exists and where" without reading implementations.

## Generate / regenerate

```bash
# from the project root, after branching and whenever source files change
.vibe/skills/wiki/scripts/repo-map.sh                 # writes .vibe/knowledge/wiki/repo-map.md
.vibe/skills/wiki/scripts/repo-map.sh --output /tmp/map.md --max-chars 4000
```

- The header records the commit the map was generated from. Regenerate on every branch and every PR; never edit the file by hand.
- Parser preference: `tree-sitter tags` if installed, then `ctags`, then a built-in grep-based signature extractor (covers Python, JS/TS, Go, Rust, Java/Kotlin, Ruby, PHP, shell). Install tree-sitter for the best maps.
- Files come from `git ls-files`; docs, `.vibe/`, `.github/`, lock files and generated files are excluded.
- Ranking: files with more symbol definitions first, then alphabetically. The map stops adding files at `--max-chars` (default 8000; ~4 chars per token, aider-style) and says how many files were truncated.

## How agents use it

1. Read `repo-map.md` **before** searching: it tells you which files matter and where symbols live.
2. Use it to pick files to read; use `rg -n` / `read_file` for exact code; use the topic pages (`index.md`) for meaning and conventions.
3. The map is structure, not semantics: it won't tell you *why* code exists. For that, read the wiki page, then the code at the cited `path:line`.

## Format

```markdown
# Repository map
Generated from commit <short-sha> on <YYYY-MM-DD> by .vibe/skills/wiki/scripts/repo-map.sh.
Do not edit by hand; regenerate. 42 files, 310 symbols (3 files truncated at 8000 chars).

## src/auth/tokens.py
- L12 class TokenService
- L34 def issue
```
