# nucew

nucew checks dates and durations for stratum hygiene problems and prints a short, stable report you can diff in CI.

nucew - stratum hygiene for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Running it

```sh
npx nucew sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/naro
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year.

## Sample output

```
nucew [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
nucew [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
nucew [pass] timestamp #3: leap seconds exist in UTC but most systems ignore them
nucew [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
nucew [note] timestamp #5: adding a month to January 31 has no single right answer
nucew [repair] timestamp #6: the IANA time zone database changes several times a year
nucew [note] timestamp #7: time zone abbreviations like CST are ambiguous across region
nucew [note] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
nucew [pass] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
