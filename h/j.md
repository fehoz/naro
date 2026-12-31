# huqoc

I wrote huqoc after the third time slim ranking in Dockerfiles broke a release; it is one Python file.

huqoc - slim ranking for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m huqoc sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
huqoc [pass] instruction #1: build arguments declared before FROM are only visible to FRO
huqoc [repair] instruction #2: the latest tag is mutable and breaks reproducible builds
huqoc [repair] instruction #3: each RUN line creates a layer, so cleanup in a later line do
huqoc [repair] instruction #4: a .dockerignore file controls what reaches the build context
huqoc [pass] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
huqoc [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
huqoc [pass] instruction #7: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

huqoc only handles slim ranking for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
