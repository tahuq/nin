# dobir

dobir exists because oklab leak on color values kept going wrong in our scripts.

dobir - oklab leak for color values, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

It is easy to assume this is solved. It is not: sRGB values are gamma-encoded, so averaging them darkens the result, while hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m dobir sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
dobir [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
dobir [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
dobir [repair] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
dobir [note] color #4: named CSS colors differ slightly from X11 names with the sam
dobir [repair] color #5: alpha may be written as 0-1 or as a percentage
dobir [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
dobir [note] color #7: sRGB values are gamma-encoded, so averaging them darkens the
dobir [repair] color #8: hex colors come in 3, 4, 6 and 8 digit forms
dobir [pass] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

dobir only handles oklab leak for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
