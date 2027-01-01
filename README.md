# BloodCell

Spreadsheet calculation engine in native Blood, part of Sami Ahmed's independent Blood application ecosystem.

## Implemented

Bounded sheet of 256 cells, exact bounded integer values, typed arithmetic formulas, dependency evaluation with per-evaluation cache, cycle and missing-cell detection, recalculation after edit.

## Verify

Blood 0.0.27 (b574eb11) is the development toolchain.

```sh
blood check
blood lint
blood test --engine vm
```

The original source has 3 executable VM tests; this draft adds 5 authored integration tests, not run in the authoring workspace.

## Scope and next steps

Rectangular workbooks (up to 256 cells) have versioned lossless snapshots, with formula references retained and validated. Heritage owns historical backup and recovery, with explicit expected revision. Strict numeric-only CSV import and value-only export reuse upstream csv; no formula execution from input. CSV accepts canonical integers or empty cells, preserves rectangular shape and rejects malformed/ragged/textual rows. Current integer range is ±1,000,000,000 and division truncates. CSV exports evaluated values, not formulas. No A1 addressing, formula text parser, UI, floats or XLSX yet. Real disk/process restart through Heritage remains unverified. Compiler check/lint/VM/native using pinned Blood 0.0.27 and exact dependency lock are required before merge.

This is a pre-alpha application core, not a production service. The Blood compiler and dependencies are themselves pre-alpha. The project does not duplicate existing generic upstream packages.

See the [ecosystem roadmap](https://github.com/SamiAhmed7777/bloodline/blob/main/ECOSYSTEM.md).

MIT license.
