# votoz

I wrote votoz after the third time vibrance rating in color values broke a release; it is one Python file.

votoz - vibrance rating for color values, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

Background. Alpha may be written as 0-1 or as a percentage. On top of that, hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m votoz sample.color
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
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
votoz [note] color #1: alpha may be written as 0-1 or as a percentage
votoz [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
votoz [pass] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
votoz [pass] color #4: named CSS colors differ slightly from X11 names with the sam
votoz [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
votoz [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
votoz [pass] color #7: alpha may be written as 0-1 or as a percentage
votoz [note] color #8: hex colors come in 3, 4, 6 and 8 digit forms
votoz [repair] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

votoz only handles vibrance rating for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
