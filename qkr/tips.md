# xibeg

xibeg checks YAML documents for terminator roster problems and prints a short, stable report you can diff in CI.

xibeg - terminator roster for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

The short version: tabs are not allowed for indentation, only spaces. Also, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx xibeg sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A document can hold several streams separated by ---.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:fehoz/naro
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
xibeg [repair] document #1: tabs are not allowed for indentation, only spaces
xibeg [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xibeg [repair] document #3: a document can hold several streams separated by ---
xibeg [pass] document #4: the Norway problem: unquoted NO, off and y become booleans u
xibeg [note] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xibeg [pass] document #6: anchors and aliases can expand exponentially (the billion la
xibeg [pass] document #7: tabs are not allowed for indentation, only spaces
xibeg [pass] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xibeg [pass] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xibeg only handles terminator roster for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
