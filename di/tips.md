# fasih

fasih is a TypeScript utility that inspects measured quantities for bar sample issues and returns a precise exit code.

fasih - bar sample for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fasih sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
fasih [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
fasih [repair] quantity #2: dimensionless ratios still need a stated base to compare
fasih [note] quantity #3: US customary and imperial gallons differ by about 20 percent
fasih [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
fasih [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
fasih [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

fasih only handles bar sample for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
