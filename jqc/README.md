# vaqux

vaqux checks measured quantities for giga inventory problems and prints a short, stable report you can diff in CI.

vaqux - giga inventory for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx vaqux sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
vaqux [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
vaqux [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
vaqux [pass] quantity #3: dimensionless ratios still need a stated base to compare
vaqux [pass] quantity #4: floating-point rounding makes repeated unit conversion drift
vaqux [pass] quantity #5: the abbreviation m can mean metre or minute depending on con
vaqux [pass] quantity #6: US customary and imperial gallons differ by about 20 percent
vaqux [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
vaqux [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
vaqux [pass] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
