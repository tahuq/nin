# pofaj

pofaj exists because http sanity on URLs kept going wrong in our scripts.

pofaj - http sanity for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

It is easy to assume this is solved. It is not: query parameter order is not significant to most servers but breaks naive caching, while default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pofaj sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
pofaj [pass] URL #1: query parameter order is not significant to most servers but
pofaj [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
pofaj [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
pofaj [pass] URL #4: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

pofaj only handles http sanity for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
