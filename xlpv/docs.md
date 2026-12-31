# meloq

meloq checks dates and durations for zoneinfo checkup problems and prints a short, stable report you can diff in CI.

meloq - zoneinfo checkup for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:fehoz/naro
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx meloq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |

## What it catches

- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
meloq [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
meloq [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
meloq [pass] timestamp #3: the IANA time zone database changes several times a year
meloq [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
meloq [pass] timestamp #5: adding a month to January 31 has no single right answer
meloq [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
meloq [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
meloq [repair] timestamp #8: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
