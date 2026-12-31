# jijux

jijux checks dates and durations for clock overview problems and prints a short, stable report you can diff in CI.

jijux - clock overview for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jijux sample.time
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
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
jijux [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
jijux [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
jijux [pass] timestamp #3: adding a month to January 31 has no single right answer
jijux [pass] timestamp #4: the IANA time zone database changes several times a year
jijux [pass] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
jijux [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
jijux [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
jijux [note] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
jijux [pass] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
