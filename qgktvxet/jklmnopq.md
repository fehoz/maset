# fazer

I wrote fazer after the third time analogous rating in color values broke a release; it is one Python file.

fazer - analogous rating for color values, in Python


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Running it

```sh
python -m fazer sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. WCAG contrast uses relative luminance, not perceived lightness. On top of that, alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/fehoz/maset
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed colors are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
fazer [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
fazer [pass] color #2: alpha may be written as 0-1 or as a percentage
fazer [repair] color #3: named CSS colors differ slightly from X11 names with the sam
fazer [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
fazer [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
fazer [pass] color #6: sRGB values are gamma-encoded, so averaging them darkens the
fazer [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
fazer [pass] color #8: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
