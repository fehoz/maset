# wuvoq

wuvoq exists because jiffy assay on dates and durations kept going wrong in our scripts.

wuvoq - jiffy assay for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, adding a month to January 31 has no single right answer.

## Running it

```sh
npx wuvoq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
wuvoq [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
wuvoq [note] timestamp #2: adding a month to January 31 has no single right answer
wuvoq [repair] timestamp #3: the IANA time zone database changes several times a year
wuvoq [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
wuvoq [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

wuvoq only handles jiffy assay for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Scope

wuvoq only handles jiffy assay for dates and durations. Anything else is left to other tools.
