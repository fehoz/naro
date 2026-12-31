# neneg

neneg exists because loc rubric on DNS records kept going wrong in our scripts.

neneg - loc rubric for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

It is easy to assume this is solved. It is not: trailing dots make a name absolute; without one it may be completed with a search domain, while TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx neneg sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:fehoz/naro
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
neneg [repair] record #1: trailing dots make a name absolute; without one it may be co
neneg [note] record #2: TXT records longer than 255 bytes are split into several str
neneg [note] record #3: a CNAME cannot coexist with other records at the same name
neneg [repair] record #4: wildcard records do not match names that exist with other ty
neneg [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
neneg [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
neneg [repair] record #7: trailing dots make a name absolute; without one it may be co
neneg [note] record #8: TXT records longer than 255 bytes are split into several str
neneg [note] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

neneg only handles loc rubric for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
