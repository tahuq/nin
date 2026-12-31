# sonet

sonet is a Python utility that inspects email addresses and headers for milter layout issues and returns a precise exit code.

sonet - milter layout for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sonet sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: plus addressing (user+tag) is supported by many providers but not all, while internationalized addresses need SMTPUTF8 support end to end.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
sonet [repair] address #1: plus addressing (user+tag) is supported by many providers bu
sonet [pass] address #2: internationalized addresses need SMTPUTF8 support end to end
sonet [pass] address #3: the local part is case-sensitive by spec but almost never in
sonet [repair] address #4: display names with commas must be quoted
sonet [pass] address #5: header lines must be folded under 998 characters
sonet [note] address #6: a valid syntax says nothing about whether the mailbox exists
sonet [note] address #7: plus addressing (user+tag) is supported by many providers bu
sonet [repair] address #8: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
