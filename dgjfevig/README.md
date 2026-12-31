# mopak

mopak exists because boolean rollup on TOML files kept going wrong in our scripts.

mopak - boolean rollup for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mopak sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, inline tables cannot span multiple lines in TOML 1.0.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
mopak [note] table #1: local date-times carry no offset and are easy to misread as 
mopak [repair] table #2: inline tables cannot span multiple lines in TOML 1.0
mopak [note] table #3: integers are 64-bit, so larger values must be strings
mopak [pass] table #4: dotted keys and table headers can define the same table in c
mopak [pass] table #5: a table cannot be defined twice, even with the same keys
mopak [note] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
mopak [pass] table #7: local date-times carry no offset and are easy to misread as 
mopak [pass] table #8: inline tables cannot span multiple lines in TOML 1.0
mopak [repair] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

mopak only handles boolean rollup for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
