# foruf

foruf exists because sorted metrics on YAML documents kept going wrong in our scripts.

foruf - sorted metrics for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Running it

```sh
npx foruf sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: tabs are not allowed for indentation, only spaces. Also, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- A document can hold several streams separated by ---.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---.

## Sample output

```
foruf [repair] document #1: tabs are not allowed for indentation, only spaces
foruf [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
foruf [note] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
foruf [repair] document #4: anchors and aliases can expand exponentially (the billion la
foruf [pass] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
foruf [repair] document #6: a document can hold several streams separated by ---
foruf [pass] document #7: tabs are not allowed for indentation, only spaces
foruf [note] document #8: the Norway problem: unquoted NO, off and y become booleans u
foruf [repair] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
