# dujul

dujul checks color values for triad lineage problems and prints a short, stable report you can diff in CI.

dujul - triad lineage for color values, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m dujul sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
dujul [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
dujul [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
dujul [repair] color #3: alpha may be written as 0-1 or as a percentage
dujul [pass] color #4: sRGB values are gamma-encoded, so averaging them darkens the
dujul [pass] color #5: named CSS colors differ slightly from X11 names with the sam
dujul [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
dujul [repair] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
dujul [repair] color #8: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

dujul only handles triad lineage for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
