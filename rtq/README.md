# hiwan

hiwan is a Python utility that inspects color values for iccprofile assay issues and returns a precise exit code.

hiwan - iccprofile assay for color values, in Python


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/maset
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hiwan sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. WCAG contrast uses relative luminance, not perceived lightness. On top of that, HSL lightness is not perceptually uniform; OKLCH is closer.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
hiwan [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
hiwan [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
hiwan [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
hiwan [repair] color #4: hex colors come in 3, 4, 6 and 8 digit forms
hiwan [pass] color #5: alpha may be written as 0-1 or as a percentage
hiwan [note] color #6: named CSS colors differ slightly from X11 names with the sam
hiwan [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
hiwan [repair] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
hiwan [pass] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

hiwan only handles iccprofile assay for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
