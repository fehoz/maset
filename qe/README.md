# decaw

I wrote decaw after the third time aliases assay in YAML documents broke a release; it is one TypeScript file.

decaw - aliases assay for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

Background. A document can hold several streams separated by ---. On top of that, anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx decaw sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces.

## Sample output

```
decaw [note] document #1: a document can hold several streams separated by ---
decaw [note] document #2: anchors and aliases can expand exponentially (the billion la
decaw [pass] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
decaw [note] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
decaw [pass] document #5: the Norway problem: unquoted NO, off and y become booleans u
decaw [repair] document #6: tabs are not allowed for indentation, only spaces
decaw [note] document #7: a document can hold several streams separated by ---
decaw [repair] document #8: anchors and aliases can expand exponentially (the billion la
decaw [pass] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

decaw only handles aliases assay for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
