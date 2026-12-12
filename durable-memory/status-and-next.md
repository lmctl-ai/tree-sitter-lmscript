# Status and next steps

The public gate checks syntax, scanner behavior, parser contracts, and corpus conformance. The documented S3 differential gate against the real checker remains unimplemented in this checkout.

- The grammar accepts planned `load_schema` clauses and `_lmcode_ HANDLE out=EXPR;` syntax. Runtime support at the pinned revision is still planned. Support in later runtime revisions is unknown.
- The analysis parser leaves name resolution, types, effects, and body validation to the checker. [DIVERGENCES.md](../DIVERGENCES.md) records known syntax differences and the scanner's limit of 1022 pending markers per statement with the checked-in headers.
- The documented next step is the S3 gate with at least 500 seeded documents against the real checker. Use the divergence classes to define the allowlist and include a control for headers with a marker and terminating semicolon on separate lines.
