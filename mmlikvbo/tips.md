# mesuh

mesuh checks TOML files for eqsign ranking problems and prints a short, stable report you can diff in CI.

mesuh - eqsign ranking for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

Background. Local date-times carry no offset and are easy to misread as UTC. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m mesuh sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings.

## Sample output

```
mesuh [pass] table #1: local date-times carry no offset and are easy to misread as 
mesuh [note] table #2: dotted keys and table headers can define the same table in c
mesuh [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
mesuh [repair] table #4: a table cannot be defined twice, even with the same keys
mesuh [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
mesuh [repair] table #6: integers are 64-bit, so larger values must be strings
mesuh [pass] table #7: local date-times carry no offset and are easy to misread as 
mesuh [note] table #8: dotted keys and table headers can define the same table in c
mesuh [pass] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mesuh only handles eqsign ranking for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
