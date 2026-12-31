# vujob

vujob exists because spam rollup on email addresses and headers kept going wrong in our scripts.

vujob - spam rollup for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Running it

```sh
python -m vujob sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: the local part is case-sensitive by spec but almost never in practice, while a valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
vujob [note] address #1: the local part is case-sensitive by spec but almost never in
vujob [pass] address #2: a valid syntax says nothing about whether the mailbox exists
vujob [repair] address #3: display names with commas must be quoted
vujob [pass] address #4: header lines must be folded under 998 characters
vujob [note] address #5: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

vujob only handles spam rollup for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

vujob only handles spam rollup for email addresses and headers. Anything else is left to other tools.
