# sorih

sorih is a Python utility that inspects Dockerfiles for restart catalog issues and returns a precise exit code.

sorih - restart catalog for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m sorih sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
sorih [pass] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
sorih [note] instruction #2: the latest tag is mutable and breaks reproducible builds
sorih [pass] instruction #3: a .dockerignore file controls what reaches the build context
sorih [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
sorih [pass] instruction #5: build arguments declared before FROM are only visible to FRO
sorih [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
sorih [repair] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
sorih [note] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sorih only handles restart catalog for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
