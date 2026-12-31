# sadak

I wrote sadak after the third time comparator metrics in version strings broke a release; it is one TypeScript file.

sadak - comparator metrics for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sadak sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

The short version: build metadata after + is ignored for precedence. Also, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
sadak [pass] version #1: build metadata after + is ignored for precedence
sadak [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
sadak [pass] version #3: numeric pre-release identifiers compare numerically, others 
sadak [repair] version #4: leading zeros in numeric fields are invalid
sadak [note] version #5: pre-release versions sort before the release with the same c
sadak [pass] version #6: a leading v is common in tags but not part of the semver gra
sadak [pass] version #7: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sadak only handles comparator metrics for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
