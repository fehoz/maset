# rituq

I wrote rituq after the third time clipping measure in color values broke a release; it is one Python file.

rituq - clipping measure for color values, in Python


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

The short version: named CSS colors differ slightly from X11 names with the same spelling. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m rituq sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/fehoz/maset
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
rituq [note] color #1: named CSS colors differ slightly from X11 names with the sam
rituq [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
rituq [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
rituq [note] color #4: WCAG contrast uses relative luminance, not perceived lightne
rituq [note] color #5: alpha may be written as 0-1 or as a percentage
rituq [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
rituq [pass] color #7: named CSS colors differ slightly from X11 names with the sam
rituq [pass] color #8: hex colors come in 3, 4, 6 and 8 digit forms
rituq [pass] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

rituq only handles clipping measure for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
