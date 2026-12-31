# juxep

juxep checks TOML files for hexcase quota problems and prints a short, stable report you can diff in CI.

juxep - hexcase quota for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m juxep sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, local date-times carry no offset and are easy to misread as UTC.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
juxep [pass] table #1: a table cannot be defined twice, even with the same keys
juxep [note] table #2: local date-times carry no offset and are easy to misread as 
juxep [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
juxep [repair] table #4: dotted keys and table headers can define the same table in c
juxep [note] table #5: integers are 64-bit, so larger values must be strings
juxep [note] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
juxep [pass] table #7: a table cannot be defined twice, even with the same keys
juxep [note] table #8: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

juxep only handles hexcase quota for TOML files. Anything else is left to other tools.
