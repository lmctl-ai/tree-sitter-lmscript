# AGENTS.md

Experimental tree-sitter grammar for LMScript (analysis and editor parser, not the runtime or checker). `_lmcode_` block bodies are exposed as `lmcode_body` nodes for reparsing with tree-sitter-lmcode.

## Relationships

```repo-map
repo: lmctl-ai/tree-sitter-lmscript
depends_on: lmctl-ai/tree-sitter-lmcode, lmctlhq/lmctl-mono, lmctlhq/skills-scripts
dependents: lmctl-ai/lmok
```

## Start here
Open [durable-memory/index.md](durable-memory/index.md) first, then read the chapters relevant to your task.

Read `README.md` (build, injection boundary, planned syntax) and `DIVERGENCES.md` (grammar versus checker boundaries).

## Layout

- `grammar.js`, `src/scanner.c` grammar and scanner; `src/parser.c` is generated and committed.
- `queries/`, `lmcode-body/` queries and body layer; `test/` and `scripts/` suites.
- `MONO-PIN`, `corpus-manifest.json` source pin and hashes of private corpus files.

## Build and test

Install tree-sitter-cli 0.27.1 in a private prefix, set `TREE_SITTER` to its binary, then `npm test` (Node 24+, C compiler).

## Rules

- Never commit contents of the private mono or skills-scripts corpora; only hashes in the manifest.
- Regenerate and commit `src/parser.c` with grammar changes.
- No secrets; Markdown docs only, no emoji.
- Do not change CI without being asked.
