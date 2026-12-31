# refal

refal checks TLS certificates for truststore measure problems and prints a short, stable report you can diff in CI.

refal - truststore measure for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m refal sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: wildcards cover exactly one label, not sub-subdomains, while intermediate certificates must be sent by the server; clients rarely fetch them.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
refal [pass] certificate #1: wildcards cover exactly one label, not sub-subdomains
refal [pass] certificate #2: intermediate certificates must be sent by the server; client
refal [note] certificate #3: public certificate lifetimes are capped and keep getting sho
refal [pass] certificate #4: the subject CN is ignored by modern clients when a SAN exten
refal [repair] certificate #5: PEM bundles can hold certificates in any order, but servers 
refal [repair] certificate #6: clock skew on a client makes a fresh certificate look not-ye
refal [note] certificate #7: wildcards cover exactly one label, not sub-subdomains
refal [pass] certificate #8: intermediate certificates must be sent by the server; client
refal [repair] certificate #9: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
