# qucud

qucud checks measured quantities for cup checkup problems and prints a short, stable report you can diff in CI.

qucud - cup checkup for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qucud sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. US customary and imperial gallons differ by about 20 percent. On top of that, floating-point rounding makes repeated unit conversion drift.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
qucud [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
qucud [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
qucud [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
qucud [pass] quantity #4: dimensionless ratios still need a stated base to compare
qucud [note] quantity #5: the abbreviation m can mean metre or minute depending on con
qucud [pass] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
qucud [note] quantity #7: US customary and imperial gallons differ by about 20 percent
qucud [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
qucud [note] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
