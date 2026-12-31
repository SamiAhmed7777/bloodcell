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

The source includes 3 executable VM tests demonstrating the public API, including failure cases.

## Scope and next steps

No A1 addressing, formula text parser, UI, floats, CSV files or XLSX yet. Use upstream csv for import/export; current integer range is ±1,000,000,000 and division truncates.

This is a pre-alpha application core, not a production service. The Blood compiler and dependencies are themselves pre-alpha. The project does not duplicate existing generic upstream packages.

See the [ecosystem roadmap](https://github.com/SamiAhmed7777/bloodline/blob/main/ECOSYSTEM.md).

MIT license.
