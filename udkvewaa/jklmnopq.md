# tibus

tibus exists because tty hotspot on Dockerfiles kept going wrong in our scripts.

tibus - tty hotspot for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m tibus sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.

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
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
tibus [pass] instruction #1: a .dockerignore file controls what reaches the build context
tibus [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
tibus [repair] instruction #3: each RUN line creates a layer, so cleanup in a later line do
tibus [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
tibus [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
tibus [note] instruction #6: build arguments declared before FROM are only visible to FRO
tibus [pass] instruction #7: a .dockerignore file controls what reaches the build context
tibus [note] instruction #8: ADD auto-extracts local tar archives while COPY does not
tibus [pass] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

tibus only handles tty hotspot for Dockerfiles. Anything else is left to other tools.
