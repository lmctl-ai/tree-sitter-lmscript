# Tuple syntax

Tuple syntax follows the hand-written LMScript parser. Commit `ff30121` aligned the grammar with the source parser's support for empty tuples, singleton tuples, and trailing commas.

Keep `()`, `(1,)`, and `(1, 2,)` accepted when editing expression rules. The [grammar](../grammar.js) defines the tuple forms, the [language corpus](../test/corpus/language.txt) checks their tree shapes, and the [contract test](../test/contracts.mjs) checks that all three parse successfully.
