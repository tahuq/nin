# wedes

wedes is a Python utility that inspects geographic coordinates for simplify breakdown issues and returns a precise exit code.

wedes - simplify breakdown for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

It is easy to assume this is solved. It is not: ring winding order matters in GeoJSON RFC 7946, while distance on a sphere is not Euclidean; haversine is the usual approximation.

## Running it

```sh
python -m wedes sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling.

## Sample output

```
wedes [note] point #1: ring winding order matters in GeoJSON RFC 7946
wedes [note] point #2: distance on a sphere is not Euclidean; haversine is the usua
wedes [note] point #3: WGS84 and web mercator coordinates look alike but are not in
wedes [repair] point #4: degrees-minutes-seconds strings use several symbol conventio
wedes [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
wedes [note] point #6: polygons that cross the antimeridian need special handling
wedes [note] point #7: ring winding order matters in GeoJSON RFC 7946
wedes [repair] point #8: distance on a sphere is not Euclidean; haversine is the usua
wedes [pass] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wedes only handles simplify breakdown for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
