# tudex

I wrote tudex after the third time feature ranking in version strings broke a release; it is one TypeScript file.

tudex - feature ranking for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tudex sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version.

## Sample output

```
tudex [pass] version #1: numeric pre-release identifiers compare numerically, others 
tudex [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
tudex [repair] version #3: build metadata after + is ignored for precedence
tudex [repair] version #4: a leading v is common in tags but not part of the semver gra
tudex [note] version #5: leading zeros in numeric fields are invalid
tudex [note] version #6: pre-release versions sort before the release with the same c
tudex [repair] version #7: numeric pre-release identifiers compare numerically, others 
tudex [repair] version #8: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
