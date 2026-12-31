# vokos

vokos checks color values for rec2020 overview problems and prints a short, stable report you can diff in CI.

vokos - rec2020 overview for color values, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vokos sample.color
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
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, named CSS colors differ slightly from X11 names with the same spelling.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
vokos [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
vokos [repair] color #2: named CSS colors differ slightly from X11 names with the sam
vokos [note] color #3: hex colors come in 3, 4, 6 and 8 digit forms
vokos [note] color #4: alpha may be written as 0-1 or as a percentage
vokos [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
vokos [pass] color #6: WCAG contrast uses relative luminance, not perceived lightne
vokos [note] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
vokos [pass] color #8: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vokos only handles rec2020 overview for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
