# jezan

jezan exists because whitepoint health on color values kept going wrong in our scripts.

jezan - whitepoint health for color values, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

It is easy to assume this is solved. It is not: named CSS colors differ slightly from X11 names with the same spelling, while WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m jezan sample.color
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
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
jezan [note] color #1: named CSS colors differ slightly from X11 names with the sam
jezan [note] color #2: WCAG contrast uses relative luminance, not perceived lightne
jezan [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
jezan [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
jezan [pass] color #5: alpha may be written as 0-1 or as a percentage
jezan [pass] color #6: hex colors come in 3, 4, 6 and 8 digit forms
jezan [pass] color #7: named CSS colors differ slightly from X11 names with the sam
jezan [note] color #8: WCAG contrast uses relative luminance, not perceived lightne
jezan [note] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

jezan only handles whitepoint health for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
