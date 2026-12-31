# lajuq

lajuq exists because tone rubric on color values kept going wrong in our scripts.

lajuq - tone rubric for color values, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m lajuq sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
lajuq [pass] color #1: alpha may be written as 0-1 or as a percentage
lajuq [note] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
lajuq [pass] color #3: hex colors come in 3, 4, 6 and 8 digit forms
lajuq [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
lajuq [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
lajuq [pass] color #6: named CSS colors differ slightly from X11 names with the sam
lajuq [repair] color #7: alpha may be written as 0-1 or as a percentage
lajuq [repair] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
lajuq [pass] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lajuq only handles tone rubric for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

lajuq only handles tone rubric for color values. Anything else is left to other tools.
