# wavas

wavas is a Python utility that inspects Dockerfiles for oomkill glance issues and returns a precise exit code.

wavas - oomkill glance for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

The short version: a .dockerignore file controls what reaches the build context. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m wavas sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
wavas [repair] instruction #1: a .dockerignore file controls what reaches the build context
wavas [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
wavas [repair] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
wavas [repair] instruction #4: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wavas only handles oomkill glance for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest instruction that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
