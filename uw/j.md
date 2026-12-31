# nones

nones checks URLs for loopback hotspot problems and prints a short, stable report you can diff in CI.

nones - loopback hotspot for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m nones sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
nones [pass] URL #1: query parameter order is not significant to most servers but
nones [note] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nones [note] URL #3: percent-encoding is case-insensitive in hex digits but many 
nones [pass] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
nones [repair] URL #5: internationalized domain names are compared in punycode form
nones [note] URL #6: default ports (80, 443) are usually dropped in canonical for
nones [pass] URL #7: query parameter order is not significant to most servers but
nones [repair] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nones [repair] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

nones only handles loopback hotspot for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
