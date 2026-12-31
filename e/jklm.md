# fibad

I wrote fibad after the third time octet hygiene in version strings broke a release; it is one TypeScript file.

fibad - octet hygiene for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

It is easy to assume this is solved. It is not: numeric pre-release identifiers compare numerically, others lexically, while leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fibad sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence.

## Sample output

```
fibad [note] version #1: numeric pre-release identifiers compare numerically, others 
fibad [pass] version #2: leading zeros in numeric fields are invalid
fibad [pass] version #3: pre-release versions sort before the release with the same c
fibad [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
fibad [repair] version #5: a leading v is common in tags but not part of the semver gra
fibad [repair] version #6: build metadata after + is ignored for precedence
fibad [pass] version #7: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

fibad only handles octet hygiene for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
