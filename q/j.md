# rewom

I wrote rewom after the third time bind listing in Dockerfiles broke a release; it is one Python file.

rewom - bind listing for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m rewom sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
rewom [note] instruction #1: a .dockerignore file controls what reaches the build context
rewom [pass] instruction #2: each RUN line creates a layer, so cleanup in a later line do
rewom [repair] instruction #3: the latest tag is mutable and breaks reproducible builds
rewom [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
rewom [note] instruction #5: build arguments declared before FROM are only visible to FRO
rewom [pass] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
rewom [pass] instruction #7: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

rewom only handles bind listing for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
