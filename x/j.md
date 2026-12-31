# vuxah

vuxah is a TypeScript utility that inspects version strings for numeric coverage issues and returns a precise exit code.

vuxah - numeric coverage for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vuxah sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
vuxah [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
vuxah [repair] version #2: pre-release versions sort before the release with the same c
vuxah [note] version #3: build metadata after + is ignored for precedence
vuxah [note] version #4: a leading v is common in tags but not part of the semver gra
vuxah [pass] version #5: leading zeros in numeric fields are invalid
vuxah [note] version #6: numeric pre-release identifiers compare numerically, others 
vuxah [repair] version #7: caret ranges treat 0.x versions differently from 1.x and abo
vuxah [pass] version #8: pre-release versions sort before the release with the same c
vuxah [note] version #9: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
