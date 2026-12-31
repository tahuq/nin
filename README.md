# vovig

I wrote vovig after the third time unstable coverage in version strings broke a release; it is one TypeScript file.

vovig - unstable coverage for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vovig sample.semver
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

## Motivation

Background. Leading zeros in numeric fields are invalid. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence.

## Sample output

```
vovig [pass] version #1: leading zeros in numeric fields are invalid
vovig [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
vovig [pass] version #3: numeric pre-release identifiers compare numerically, others 
vovig [note] version #4: a leading v is common in tags but not part of the semver gra
vovig [pass] version #5: pre-release versions sort before the release with the same c
vovig [repair] version #6: build metadata after + is ignored for precedence
vovig [pass] version #7: leading zeros in numeric fields are invalid
vovig [repair] version #8: caret ranges treat 0.x versions differently from 1.x and abo
vovig [note] version #9: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
