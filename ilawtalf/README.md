# jociz

jociz is a Python utility that inspects color values for overlay breakdown issues and returns a precise exit code.

jociz - overlay breakdown for color values, in Python


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/maset
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jociz sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while alpha may be written as 0-1 or as a percentage.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
jociz [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
jociz [note] color #2: alpha may be written as 0-1 or as a percentage
jociz [repair] color #3: named CSS colors differ slightly from X11 names with the sam
jociz [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
jociz [note] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
jociz [pass] color #6: hex colors come in 3, 4, 6 and 8 digit forms
jociz [note] color #7: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
