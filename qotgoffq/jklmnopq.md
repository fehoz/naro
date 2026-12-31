# calew

I wrote calew after the third time hsla hygiene in color values broke a release; it is one Python file.

calew - hsla hygiene for color values, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m calew sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
calew [note] color #1: alpha may be written as 0-1 or as a percentage
calew [repair] color #2: named CSS colors differ slightly from X11 names with the sam
calew [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
calew [pass] color #4: sRGB values are gamma-encoded, so averaging them darkens the
calew [note] color #5: WCAG contrast uses relative luminance, not perceived lightne
calew [note] color #6: hex colors come in 3, 4, 6 and 8 digit forms
calew [pass] color #7: alpha may be written as 0-1 or as a percentage
calew [repair] color #8: named CSS colors differ slightly from X11 names with the sam
calew [repair] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
