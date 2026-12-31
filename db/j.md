# nufob

nufob is a Python utility that inspects URLs for reencode layout issues and returns a precise exit code.

nufob - reencode layout for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nufob sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form.

## Sample output

```
nufob [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
nufob [pass] URL #2: query parameter order is not significant to most servers but
nufob [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
nufob [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nufob [note] URL #5: percent-encoding is case-insensitive in hex digits but many 
nufob [note] URL #6: internationalized domain names are compared in punycode form
nufob [pass] URL #7: default ports (80, 443) are usually dropped in canonical for
nufob [pass] URL #8: query parameter order is not significant to most servers but
nufob [note] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
