# wixuz

wixuz is a TypeScript utility that inspects measured quantities for factor leak issues and returns a precise exit code.

wixuz - factor leak for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/naro/releases) and [wiki](https://github.com/fehoz/naro/wiki)

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx wixuz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:fehoz/naro
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
wixuz [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
wixuz [repair] quantity #2: US customary and imperial gallons differ by about 20 percent
wixuz [pass] quantity #3: dimensionless ratios still need a stated base to compare
wixuz [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
wixuz [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
wixuz [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
wixuz [note] quantity #7: floating-point rounding makes repeated unit conversion drift
wixuz [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
wixuz [note] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wixuz only handles factor leak for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
