# walor

I wrote walor after the third time formerr rollup in DNS records broke a release; it is one TypeScript file.

walor - formerr rollup for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

It is easy to assume this is solved. It is not: TXT records longer than 255 bytes are split into several strings, while trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx walor sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:fehoz/naro
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types.

## Sample output

```
walor [note] record #1: TXT records longer than 255 bytes are split into several str
walor [repair] record #2: trailing dots make a name absolute; without one it may be co
walor [pass] record #3: a CNAME cannot coexist with other records at the same name
walor [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
walor [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
walor [repair] record #6: wildcard records do not match names that exist with other ty
walor [note] record #7: TXT records longer than 255 bytes are split into several str
walor [repair] record #8: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

walor only handles formerr rollup for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
