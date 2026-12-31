# xaceb

xaceb checks YAML documents for sorted grade problems and prints a short, stable report you can diff in CI.

xaceb - sorted grade for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

The short version: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Also, tabs are not allowed for indentation, only spaces.

## Running it

```sh
npx xaceb sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:fehoz/naro
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
xaceb [pass] document #1: the Norway problem: unquoted NO, off and y become booleans u
xaceb [repair] document #2: tabs are not allowed for indentation, only spaces
xaceb [note] document #3: anchors and aliases can expand exponentially (the billion la
xaceb [pass] document #4: a document can hold several streams separated by ---
xaceb [note] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xaceb [pass] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xaceb [pass] document #7: the Norway problem: unquoted NO, off and y become booleans u
xaceb [note] document #8: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

xaceb only handles sorted grade for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
