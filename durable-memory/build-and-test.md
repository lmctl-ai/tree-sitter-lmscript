# Build and test

The public gate uses Node 24 or newer, a C compiler, and Tree-sitter CLI 0.27.1. Run it from the repository root using a private installation of the CLI.

```sh
npm install --prefix /tmp/lmscript-tree-sitter tree-sitter-cli@0.27.1
export TREE_SITTER=/tmp/lmscript-tree-sitter/node_modules/.bin/tree-sitter
npm test
```

[scripts/test.mjs](../scripts/test.mjs) generates both parsers, runs their corpus and contract tests, checks the body layer and public conformance, and runs failing controls. The [CI workflow](../.github/workflows/ci.yml) also checks generated-file freshness on Ubuntu and macOS. Commit regenerated parser artifacts with grammar changes.

For private conformance, point both variables at local checkouts and run:

```sh
MONO_ROOT=/path/to/lmctl-mono SKILLS_ROOT=/path/to/skills-scripts \
  node scripts/conformance.mjs --live
```

The scan requires mono's `lmscript/examples` and skills-scripts' `lms-driven`, `lms-lib`, `lms-adhoc`, `quickrun`, and `tests` directories. The manifest records file hashes. Keep private corpus contents out of this repository. See the [README](../README.md) for manifest updates.
