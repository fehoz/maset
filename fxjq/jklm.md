# foqoj

I wrote foqoj after the third time jiffy rating in dates and durations broke a release; it is one TypeScript file.

foqoj - jiffy rating for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx foqoj sample.time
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
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
foqoj [repair] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
foqoj [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
foqoj [pass] timestamp #3: the IANA time zone database changes several times a year
foqoj [pass] timestamp #4: adding a month to January 31 has no single right answer
foqoj [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
foqoj [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
foqoj [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

foqoj only handles jiffy rating for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
