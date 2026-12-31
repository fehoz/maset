# cugaq

cugaq exists because limits catalog on Dockerfiles kept going wrong in our scripts.

cugaq - limits catalog for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/maset
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cugaq sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.
- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
cugaq [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
cugaq [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
cugaq [note] instruction #3: build arguments declared before FROM are only visible to FRO
cugaq [pass] instruction #4: the latest tag is mutable and breaks reproducible builds
cugaq [repair] instruction #5: a .dockerignore file controls what reaches the build context
cugaq [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
cugaq [repair] instruction #7: each RUN line creates a layer, so cleanup in a later line do
cugaq [note] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
cugaq [note] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
