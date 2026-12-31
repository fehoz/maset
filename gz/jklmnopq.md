# jarih

jarih exists because ulimit hygiene on Dockerfiles kept going wrong in our scripts.

jarih - ulimit hygiene for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

It is easy to assume this is solved. It is not: shell-form CMD runs under /bin/sh -c and does not receive signals directly, while build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m jarih sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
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
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context.

## Sample output

```
jarih [repair] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
jarih [note] instruction #2: build arguments declared before FROM are only visible to FRO
jarih [pass] instruction #3: the latest tag is mutable and breaks reproducible builds
jarih [note] instruction #4: each RUN line creates a layer, so cleanup in a later line do
jarih [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
jarih [repair] instruction #6: a .dockerignore file controls what reaches the build context
jarih [repair] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
jarih [note] instruction #8: build arguments declared before FROM are only visible to FRO
jarih [note] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
