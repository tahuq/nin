# lusok

lusok is a Python utility that inspects Dockerfiles for volume listing issues and returns a precise exit code.

lusok - volume listing for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Running it

```sh
python -m lusok sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
lusok [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
lusok [note] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
lusok [note] instruction #3: the latest tag is mutable and breaks reproducible builds
lusok [note] instruction #4: a .dockerignore file controls what reaches the build context
lusok [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
lusok [repair] instruction #6: build arguments declared before FROM are only visible to FRO
lusok [note] instruction #7: ADD auto-extracts local tar archives while COPY does not
lusok [pass] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
lusok [note] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
