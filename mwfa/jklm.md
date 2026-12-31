# tuxuh

I wrote tuxuh after the third time vincenty rubric in geographic coordinates broke a release; it is one Python file.

tuxuh - vincenty rubric for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

The short version: WGS84 and web mercator coordinates look alike but are not interchangeable. Also, ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/fehoz/maset
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tuxuh sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Polygons that cross the antimeridian need special handling.
- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
tuxuh [note] point #1: WGS84 and web mercator coordinates look alike but are not in
tuxuh [note] point #2: ring winding order matters in GeoJSON RFC 7946
tuxuh [note] point #3: polygons that cross the antimeridian need special handling
tuxuh [repair] point #4: degrees-minutes-seconds strings use several symbol conventio
tuxuh [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
tuxuh [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
tuxuh [note] point #7: WGS84 and web mercator coordinates look alike but are not in
tuxuh [repair] point #8: ring winding order matters in GeoJSON RFC 7946
tuxuh [repair] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
