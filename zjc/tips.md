# dotij

dotij is a Python utility that inspects color values for gammaramp measure issues and returns a precise exit code.

dotij - gammaramp measure for color values, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

The short version: named CSS colors differ slightly from X11 names with the same spelling. Also, HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m dotij sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.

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
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
dotij [pass] color #1: named CSS colors differ slightly from X11 names with the sam
dotij [note] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
dotij [pass] color #3: WCAG contrast uses relative luminance, not perceived lightne
dotij [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
dotij [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
dotij [note] color #6: alpha may be written as 0-1 or as a percentage
dotij [repair] color #7: named CSS colors differ slightly from X11 names with the sam
dotij [note] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

dotij only handles gammaramp measure for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
