# zaceh

zaceh checks geographic coordinates for spheroid review problems and prints a short, stable report you can diff in CI.

zaceh - spheroid review for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zaceh sample.geo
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
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. GeoJSON puts longitude before latitude, the reverse of most maps. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.
- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
zaceh [note] point #1: GeoJSON puts longitude before latitude, the reverse of most 
zaceh [note] point #2: degrees-minutes-seconds strings use several symbol conventio
zaceh [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
zaceh [repair] point #4: ring winding order matters in GeoJSON RFC 7946
zaceh [note] point #5: polygons that cross the antimeridian need special handling
zaceh [repair] point #6: WGS84 and web mercator coordinates look alike but are not in
zaceh [pass] point #7: GeoJSON puts longitude before latitude, the reverse of most 
zaceh [note] point #8: degrees-minutes-seconds strings use several symbol conventio
zaceh [pass] point #9: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
