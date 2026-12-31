# hotix

hotix exists because candidate sanity on version strings kept going wrong in our scripts.

hotix - candidate sanity for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hotix sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, a leading v is common in tags but not part of the semver grammar.

## What it catches

- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
hotix [repair] version #1: pre-release versions sort before the release with the same c
hotix [pass] version #2: a leading v is common in tags but not part of the semver gra
hotix [repair] version #3: build metadata after + is ignored for precedence
hotix [pass] version #4: numeric pre-release identifiers compare numerically, others 
hotix [pass] version #5: leading zeros in numeric fields are invalid
hotix [repair] version #6: caret ranges treat 0.x versions differently from 1.x and abo
hotix [note] version #7: pre-release versions sort before the release with the same c
hotix [note] version #8: a leading v is common in tags but not part of the semver gra
hotix [pass] version #9: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
