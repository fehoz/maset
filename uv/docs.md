# jozos

jozos exists because meridian breakdown on geographic coordinates kept going wrong in our scripts.

jozos - meridian breakdown for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/maset/releases) and [wiki](https://github.com/fehoz/maset/wiki)

## Motivation

The short version: GeoJSON puts longitude before latitude, the reverse of most maps. Also, ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m jozos sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/fehoz/maset
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
jozos [pass] point #1: GeoJSON puts longitude before latitude, the reverse of most 
jozos [pass] point #2: ring winding order matters in GeoJSON RFC 7946
jozos [pass] point #3: distance on a sphere is not Euclidean; haversine is the usua
jozos [pass] point #4: polygons that cross the antimeridian need special handling
jozos [note] point #5: WGS84 and web mercator coordinates look alike but are not in
jozos [pass] point #6: degrees-minutes-seconds strings use several symbol conventio
jozos [pass] point #7: GeoJSON puts longitude before latitude, the reverse of most 
jozos [note] point #8: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jozos only handles meridian breakdown for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
