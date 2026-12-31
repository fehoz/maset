# nexis

nexis exists because dname review on DNS records kept going wrong in our scripts.

nexis - dname review for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

Background. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx nexis sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:fehoz/maset
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types.

## Sample output

```
nexis [note] record #1: TTLs are cached by resolvers, so lowering one takes effect o
nexis [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
nexis [repair] record #3: TXT records longer than 255 bytes are split into several str
nexis [repair] record #4: a CNAME cannot coexist with other records at the same name
nexis [pass] record #5: trailing dots make a name absolute; without one it may be co
nexis [pass] record #6: wildcard records do not match names that exist with other ty
nexis [pass] record #7: TTLs are cached by resolvers, so lowering one takes effect o
nexis [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
nexis [note] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

nexis only handles dname review for DNS records. Anything else is left to other tools.
