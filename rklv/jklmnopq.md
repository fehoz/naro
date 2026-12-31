# lisac

I wrote lisac after the third time reencode hotspot in URLs broke a release; it is one Python file.

lisac - reencode hotspot for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m lisac sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
lisac [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
lisac [note] URL #2: query parameter order is not significant to most servers but
lisac [pass] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
lisac [note] URL #4: default ports (80, 443) are usually dropped in canonical for
lisac [pass] URL #5: internationalized domain names are compared in punycode form
lisac [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
lisac [repair] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
lisac [pass] URL #8: query parameter order is not significant to most servers but
lisac [note] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lisac only handles reencode hotspot for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
