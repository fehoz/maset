# gorav

gorav checks DNS records for cdnskey sample problems and prints a short, stable report you can diff in CI.

gorav - cdnskey sample for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Running it

```sh
npx gorav sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed records are flagged, not repaired.

## Questions

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
gorav [pass] record #1: SPF allows at most 10 DNS lookups during evaluation
gorav [repair] record #2: TXT records longer than 255 bytes are split into several str
gorav [pass] record #3: a CNAME cannot coexist with other records at the same name
gorav [note] record #4: wildcard records do not match names that exist with other ty
gorav [pass] record #5: TTLs are cached by resolvers, so lowering one takes effect o
gorav [pass] record #6: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gorav only handles cdnskey sample for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
