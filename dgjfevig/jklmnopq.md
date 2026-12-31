# gifed

gifed checks TOML files for extend catalog problems and prints a short, stable report you can diff in CI.

gifed - extend catalog for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

It is easy to assume this is solved. It is not: dotted keys and table headers can define the same table in conflicting ways, while arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m gifed sample.toml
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
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
gifed [note] table #1: dotted keys and table headers can define the same table in c
gifed [pass] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
gifed [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
gifed [repair] table #4: a table cannot be defined twice, even with the same keys
gifed [pass] table #5: integers are 64-bit, so larger values must be strings
gifed [repair] table #6: local date-times carry no offset and are easy to misread as 
gifed [repair] table #7: dotted keys and table headers can define the same table in c
gifed [repair] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
gifed [note] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gifed only handles extend catalog for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
