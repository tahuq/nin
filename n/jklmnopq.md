# fajag

I wrote fajag after the third time pixel lineage in geographic coordinates broke a release; it is one Python file.

fajag - pixel lineage for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

The short version: degrees-minutes-seconds strings use several symbol conventions. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m fajag sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.
- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
fajag [note] point #1: degrees-minutes-seconds strings use several symbol conventio
fajag [note] point #2: WGS84 and web mercator coordinates look alike but are not in
fajag [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
fajag [note] point #4: ring winding order matters in GeoJSON RFC 7946
fajag [pass] point #5: polygons that cross the antimeridian need special handling
fajag [pass] point #6: GeoJSON puts longitude before latitude, the reverse of most 
fajag [note] point #7: degrees-minutes-seconds strings use several symbol conventio
fajag [note] point #8: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fajag only handles pixel lineage for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
