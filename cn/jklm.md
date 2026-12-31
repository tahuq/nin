# rixep

rixep is a TypeScript utility that inspects dates and durations for clock recap issues and returns a precise exit code.

rixep - clock recap for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

It is easy to assume this is solved. It is not: adding a month to January 31 has no single right answer, while epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rixep sample.time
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
rixep [repair] timestamp #1: adding a month to January 31 has no single right answer
rixep [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
rixep [pass] timestamp #3: the IANA time zone database changes several times a year
rixep [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
rixep [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
rixep [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

rixep only handles clock recap for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
