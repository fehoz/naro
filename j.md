# bamis

I wrote bamis after the third time builder review in Dockerfiles broke a release; it is one Python file.

bamis - builder review for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m bamis sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/fehoz/naro
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context.

## Sample output

```
bamis [repair] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
bamis [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
bamis [repair] instruction #3: each RUN line creates a layer, so cleanup in a later line do
bamis [note] instruction #4: the latest tag is mutable and breaks reproducible builds
bamis [repair] instruction #5: build arguments declared before FROM are only visible to FRO
bamis [pass] instruction #6: a .dockerignore file controls what reaches the build context
bamis [pass] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
bamis [note] instruction #8: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

bamis only handles builder review for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
