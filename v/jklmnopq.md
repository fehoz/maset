# ligab

ligab is a TypeScript utility that inspects version strings for metadata sweep issues and returns a precise exit code.

ligab - metadata sweep for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx ligab sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
ligab [pass] version #1: pre-release versions sort before the release with the same c
ligab [repair] version #2: caret ranges treat 0.x versions differently from 1.x and abo
ligab [note] version #3: build metadata after + is ignored for precedence
ligab [note] version #4: numeric pre-release identifiers compare numerically, others 
ligab [note] version #5: leading zeros in numeric fields are invalid
ligab [repair] version #6: a leading v is common in tags but not part of the semver gra
ligab [note] version #7: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ligab only handles metadata sweep for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
