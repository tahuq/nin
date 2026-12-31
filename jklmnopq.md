# mirad

mirad is a TypeScript utility that inspects YAML documents for dedent assay issues and returns a precise exit code.

mirad - dedent assay for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

The short version: tabs are not allowed for indentation, only spaces. Also, a document can hold several streams separated by ---.

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx mirad sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
mirad [pass] document #1: tabs are not allowed for indentation, only spaces
mirad [pass] document #2: a document can hold several streams separated by ---
mirad [pass] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
mirad [repair] document #4: anchors and aliases can expand exponentially (the billion la
mirad [note] document #5: the Norway problem: unquoted NO, off and y become booleans u
mirad [pass] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
mirad [repair] document #7: tabs are not allowed for indentation, only spaces
mirad [note] document #8: a document can hold several streams separated by ---
mirad [pass] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
