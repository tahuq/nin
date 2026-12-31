# baqih

I wrote baqih after the third time smarthost review in email addresses and headers broke a release; it is one Python file.

baqih - smarthost review for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, a valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m baqih sample.email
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
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted.

## Sample output

```
baqih [note] address #1: the local part is case-sensitive by spec but almost never in
baqih [pass] address #2: a valid syntax says nothing about whether the mailbox exists
baqih [note] address #3: plus addressing (user+tag) is supported by many providers bu
baqih [repair] address #4: header lines must be folded under 998 characters
baqih [repair] address #5: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

baqih only handles smarthost review for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
