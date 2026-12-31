# quwuv

I wrote quwuv after the third time lightdark scorecard in color values broke a release; it is one Python file.

quwuv - lightdark scorecard for color values, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m quwuv sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
quwuv [note] color #1: WCAG contrast uses relative luminance, not perceived lightne
quwuv [pass] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
quwuv [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
quwuv [pass] color #4: alpha may be written as 0-1 or as a percentage
quwuv [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
quwuv [pass] color #6: named CSS colors differ slightly from X11 names with the sam
quwuv [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
quwuv [repair] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
quwuv [repair] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

quwuv only handles lightdark scorecard for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
