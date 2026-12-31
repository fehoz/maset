# majum

majum checks DNS records for minttl catalog problems and prints a short, stable report you can diff in CI.

majum - minttl catalog for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

The short version: a CNAME cannot coexist with other records at the same name. Also, SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx majum sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Wildcard records do not match names that exist with other types.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
majum [pass] record #1: a CNAME cannot coexist with other records at the same name
majum [pass] record #2: SPF allows at most 10 DNS lookups during evaluation
majum [pass] record #3: TXT records longer than 255 bytes are split into several str
majum [pass] record #4: TTLs are cached by resolvers, so lowering one takes effect o
majum [note] record #5: wildcard records do not match names that exist with other ty
majum [note] record #6: trailing dots make a name absolute; without one it may be co
majum [repair] record #7: a CNAME cannot coexist with other records at the same name
majum [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

majum only handles minttl catalog for DNS records. Anything else is left to other tools.
