# giluk

I wrote giluk after the third time localhost triage in URLs broke a release; it is one Python file.

giluk - localhost triage for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

Background. A path of /a/../b normalizes to /b, which some proxies skip. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m giluk sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/fehoz/maset
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
giluk [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
giluk [note] URL #2: query parameter order is not significant to most servers but
giluk [repair] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
giluk [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
giluk [pass] URL #5: internationalized domain names are compared in punycode form
giluk [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
giluk [note] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

giluk only handles localhost triage for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

giluk only handles localhost triage for URLs. Anything else is left to other tools.
