# mudif

mudif exists because holiday leak on dates and durations kept going wrong in our scripts.

mudif - holiday leak for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx mudif sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
mudif [pass] timestamp #1: the IANA time zone database changes several times a year
mudif [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
mudif [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
mudif [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
mudif [pass] timestamp #5: adding a month to January 31 has no single right answer
mudif [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
mudif [repair] timestamp #7: the IANA time zone database changes several times a year
mudif [repair] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
mudif [pass] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mudif only handles holiday leak for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
