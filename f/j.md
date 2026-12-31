# xilic

xilic checks color values for gradient measure problems and prints a short, stable report you can diff in CI.

xilic - gradient measure for color values, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xilic sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Named CSS colors differ slightly from X11 names with the same spelling. On top of that, WCAG contrast uses relative luminance, not perceived lightness.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
xilic [note] color #1: named CSS colors differ slightly from X11 names with the sam
xilic [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
xilic [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
xilic [repair] color #4: hex colors come in 3, 4, 6 and 8 digit forms
xilic [pass] color #5: alpha may be written as 0-1 or as a percentage
xilic [repair] color #6: sRGB values are gamma-encoded, so averaging them darkens the
xilic [repair] color #7: named CSS colors differ slightly from X11 names with the sam
xilic [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
xilic [note] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xilic only handles gradient measure for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
