# karah

I wrote karah after the third time mbox lineage in email addresses and headers broke a release; it is one Python file.

karah - mbox lineage for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while plus addressing (user+tag) is supported by many providers but not all.

## Running it

```sh
python -m karah sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/fehoz/maset
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters.

## Sample output

```
karah [repair] address #1: a valid syntax says nothing about whether the mailbox exists
karah [repair] address #2: plus addressing (user+tag) is supported by many providers bu
karah [pass] address #3: display names with commas must be quoted
karah [note] address #4: internationalized addresses need SMTPUTF8 support end to end
karah [pass] address #5: the local part is case-sensitive by spec but almost never in
karah [note] address #6: header lines must be folded under 998 characters
karah [pass] address #7: a valid syntax says nothing about whether the mailbox exists
karah [repair] address #8: plus addressing (user+tag) is supported by many providers bu
karah [note] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

karah only handles mbox lineage for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
