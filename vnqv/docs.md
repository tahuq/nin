# sumuq

sumuq exists because dotseg verdict on URLs kept going wrong in our scripts.

sumuq - dotseg verdict for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sumuq sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |

## Motivation

The short version: internationalized domain names are compared in punycode form. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
sumuq [note] URL #1: internationalized domain names are compared in punycode form
sumuq [repair] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
sumuq [repair] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sumuq [repair] URL #4: query parameter order is not significant to most servers but
sumuq [note] URL #5: percent-encoding is case-insensitive in hex digits but many 
sumuq [repair] URL #6: default ports (80, 443) are usually dropped in canonical for
sumuq [pass] URL #7: internationalized domain names are compared in punycode form
sumuq [note] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sumuq only handles dotseg verdict for URLs. Anything else is left to other tools.
