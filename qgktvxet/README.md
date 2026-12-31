# bopun

bopun checks dates and durations for isoweek grade problems and prints a short, stable report you can diff in CI.

bopun - isoweek grade for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, adding a month to January 31 has no single right answer.

## Running it

```sh
npx bopun sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
bopun [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
bopun [repair] timestamp #2: adding a month to January 31 has no single right answer
bopun [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
bopun [note] timestamp #4: the IANA time zone database changes several times a year
bopun [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
bopun [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
bopun [note] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
bopun [pass] timestamp #8: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

bopun only handles isoweek grade for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
