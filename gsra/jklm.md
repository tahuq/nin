# nutus

nutus checks dates and durations for transition breakdown problems and prints a short, stable report you can diff in CI.

nutus - transition breakdown for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx nutus sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
nutus [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
nutus [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
nutus [pass] timestamp #3: the IANA time zone database changes several times a year
nutus [pass] timestamp #4: adding a month to January 31 has no single right answer
nutus [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
nutus [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
nutus [note] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nutus only handles transition breakdown for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

nutus only handles transition breakdown for dates and durations. Anything else is left to other tools.
