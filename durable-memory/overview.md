# Overview

This repository provides an experimental Tree-sitter grammar for LMScript editor and analysis tools. It covers statements, expressions, imports, packages, recover points, command literals, strings, and queued data blocks. Semantic validation belongs to the LMScript checker.

- [grammar.js](../grammar.js) defines the outer syntax and [src/scanner.c](../src/scanner.c) handles context-sensitive tokens and queued blocks. Consumers compile the scanner with the checked-in generated parser.
- [queries/](../queries/) contains the injection query, and [lmcode-body/](../lmcode-body/) contains the companion grammar for LMCode bodies.
- [test/](../test/) and [scripts/](../scripts/) provide fixtures and verification. [MONO-PIN](../MONO-PIN) identifies the reference parser revision, and [corpus-manifest.json](../corpus-manifest.json) stores hashes from the private corpus scan.

See [README.md](../README.md) for the language contract and [DIVERGENCES.md](../DIVERGENCES.md) for analysis-parser boundaries.
