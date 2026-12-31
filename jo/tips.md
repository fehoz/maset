# qumut

qumut is a Python utility that inspects Dockerfiles for ulimit metrics issues and returns a precise exit code.

qumut - ulimit metrics for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

Background. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. On top of that, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m qumut sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/fehoz/maset
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context.

## Sample output

```
qumut [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
qumut [note] instruction #2: build arguments declared before FROM are only visible to FRO
qumut [repair] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
qumut [note] instruction #4: the latest tag is mutable and breaks reproducible builds
qumut [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
qumut [repair] instruction #6: a .dockerignore file controls what reaches the build context
qumut [note] instruction #7: each RUN line creates a layer, so cleanup in a later line do
qumut [note] instruction #8: build arguments declared before FROM are only visible to FRO
qumut [repair] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
