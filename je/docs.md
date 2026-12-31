# tonar

tonar is a TypeScript utility that inspects dates and durations for clock health issues and returns a precise exit code.

tonar - clock health for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tonar sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, adding a month to January 31 has no single right answer.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
tonar [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
tonar [pass] timestamp #2: adding a month to January 31 has no single right answer
tonar [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
tonar [repair] timestamp #4: the IANA time zone database changes several times a year
tonar [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
tonar [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
tonar [note] timestamp #7: time zone abbreviations like CST are ambiguous across region
tonar [pass] timestamp #8: adding a month to January 31 has no single right answer
tonar [repair] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
