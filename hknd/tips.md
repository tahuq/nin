# wehif

wehif checks Dockerfiles for squash rollup problems and prints a short, stable report you can diff in CI.

wehif - squash rollup for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m wehif sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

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
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
wehif [repair] instruction #1: a .dockerignore file controls what reaches the build context
wehif [repair] instruction #2: build arguments declared before FROM are only visible to FRO
wehif [pass] instruction #3: ADD auto-extracts local tar archives while COPY does not
wehif [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
wehif [note] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
wehif [note] instruction #6: the latest tag is mutable and breaks reproducible builds
wehif [pass] instruction #7: a .dockerignore file controls what reaches the build context
wehif [note] instruction #8: build arguments declared before FROM are only visible to FRO
wehif [repair] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
