# jupod

jupod checks version strings for satisfies tally problems and prints a short, stable report you can diff in CI.

jupod - satisfies tally for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, build metadata after + is ignored for precedence.

## Running it

```sh
npx jupod sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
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
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid.

## Sample output

```
jupod [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
jupod [pass] version #2: build metadata after + is ignored for precedence
jupod [note] version #3: pre-release versions sort before the release with the same c
jupod [note] version #4: a leading v is common in tags but not part of the semver gra
jupod [note] version #5: numeric pre-release identifiers compare numerically, others 
jupod [repair] version #6: leading zeros in numeric fields are invalid
jupod [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
jupod [repair] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jupod only handles satisfies tally for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
