# AGENTS.md

## graphify knowledge graph

This repo has a graphify knowledge graph of the codebase in `graphify-out/` (gitignored, local only).

**Before starting new work, queries, or refactor investigations:**

- Run `graphify query "<question>"` to get a scoped subgraph answer, or open `graphify-out/graph.html` in a browser to explore visually.

**After making code changes:**

- Run `graphify update` to incrementally re-extract only new/changed files (cheap; AST is deterministic and needs no API key).

**Guidelines:**

- Prefer `graphify query` over grepping/tracing imports by hand for architecture questions ("what calls X", "how does Y flow").
- `graphify-out/` is regenerated output — never hand-edit it, and never commit it (see `.gitignore`).
- A rebuild is only needed with `--force` if files were deleted deliberately and the shrink guard refuses an `--update`.
