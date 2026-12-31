# xumew

xumew is a Python utility that inspects TLS certificates for sslv2 rollup issues and returns a precise exit code.

xumew - sslv2 rollup for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xumew sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: PEM bundles can hold certificates in any order, but servers expect leaf first. Also, public certificate lifetimes are capped and keep getting shorter.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
xumew [pass] certificate #1: PEM bundles can hold certificates in any order, but servers 
xumew [repair] certificate #2: public certificate lifetimes are capped and keep getting sho
xumew [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
xumew [pass] certificate #4: wildcards cover exactly one label, not sub-subdomains
xumew [repair] certificate #5: intermediate certificates must be sent by the server; client
xumew [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
xumew [pass] certificate #7: PEM bundles can hold certificates in any order, but servers 
xumew [repair] certificate #8: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
