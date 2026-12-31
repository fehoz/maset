# sopiz

sopiz checks measured quantities for dimension overview problems and prints a short, stable report you can diff in CI.

sopiz - dimension overview for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx sopiz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
sopiz [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
sopiz [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
sopiz [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
sopiz [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
sopiz [repair] quantity #5: dimensionless ratios still need a stated base to compare
sopiz [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
sopiz [pass] quantity #7: the abbreviation m can mean metre or minute depending on con
sopiz [repair] quantity #8: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

sopiz only handles dimension overview for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
