# LMCode body parsing

LMScript exposes opaque body ranges in the outer tree and uses a companion parser for LMCode body templates. This keeps single-line formatted strings in the LMScript syntax layer.

- The outer grammar exposes nonempty `_lmcode_` and `_dsl_` bodies as `lmcode_body`. The range excludes the header and closer and preserves the physical body text and line endings. Consumers rebase inner positions to the host document.
- [queries/injections.scm](../queries/injections.scm) selects `lmscript_lmcode` for the body range. The companion extends the pinned ordinary LMCode grammar with formatted strings and exposes a named `lmscript_lmcode_body` under `source_file`.
- LMScript's compiler expands these templates before passing ordinary source to the inner compiler. The standalone LMCode grammar rejects formatted strings. The [vendor pin](../lmcode-body/vendor/UPSTREAM.json) records the upstream revision and digests, and [body-layer tests](../test/body-layer.mjs) check the grammar boundary.

See the [README](../README.md) for the scanner and injection contract.
