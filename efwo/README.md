# bafen

bafen is a TypeScript utility that inspects YAML documents for keyorder rollup issues and returns a precise exit code.

bafen - keyorder rollup for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

Background. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. On top of that, anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx bafen sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:fehoz/naro
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces.

## Sample output

```
bafen [repair] document #1: the Norway problem: unquoted NO, off and y become booleans u
bafen [note] document #2: anchors and aliases can expand exponentially (the billion la
bafen [pass] document #3: a document can hold several streams separated by ---
bafen [note] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
bafen [pass] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
bafen [pass] document #6: tabs are not allowed for indentation, only spaces
bafen [note] document #7: the Norway problem: unquoted NO, off and y become booleans u
bafen [pass] document #8: anchors and aliases can expand exponentially (the billion la
bafen [note] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bafen only handles keyorder rollup for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
