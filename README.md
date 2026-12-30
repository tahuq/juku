# hamet

hamet handles crs score for geographic coordinates with no configuration and no third-party packages.

hamet - crs score for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/juku/releases) and [wiki](https://github.com/tahuq/juku/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/juku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hamet sample.geo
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
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |
| `-` | read from stdin |

## Motivation

Background. Distance on a sphere is not Euclidean; haversine is the usual approximation. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.
- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
hamet [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
hamet [note] point #2: WGS84 and web mercator coordinates look alike but are not in
hamet [pass] point #3: degrees-minutes-seconds strings use several symbol conventio
hamet [note] point #4: ring winding order matters in GeoJSON RFC 7946
hamet [pass] point #5: polygons that cross the antimeridian need special handling
hamet [note] point #6: GeoJSON puts longitude before latitude, the reverse of most 
hamet [repair] point #7: distance on a sphere is not Euclidean; haversine is the usua
hamet [note] point #8: WGS84 and web mercator coordinates look alike but are not in
hamet [pass] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
