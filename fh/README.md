# rozin

rozin exists because displayp3 outline on color values kept going wrong in our scripts.

rozin - displayp3 outline for color values, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m rozin sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
rozin [repair] color #1: alpha may be written as 0-1 or as a percentage
rozin [note] color #2: sRGB values are gamma-encoded, so averaging them darkens the
rozin [repair] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
rozin [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
rozin [pass] color #5: named CSS colors differ slightly from X11 names with the sam
rozin [repair] color #6: hex colors come in 3, 4, 6 and 8 digit forms
rozin [repair] color #7: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

rozin only handles displayp3 outline for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
