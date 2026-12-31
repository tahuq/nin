# wetuz

I wrote wetuz after the third time lumen assay in measured quantities broke a release; it is one TypeScript file.

wetuz - lumen assay for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx wetuz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
wetuz [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
wetuz [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
wetuz [repair] quantity #3: dimensionless ratios still need a stated base to compare
wetuz [note] quantity #4: floating-point rounding makes repeated unit conversion drift
wetuz [note] quantity #5: the abbreviation m can mean metre or minute depending on con
wetuz [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
wetuz [note] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
wetuz [pass] quantity #8: US customary and imperial gallons differ by about 20 percent
wetuz [note] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
