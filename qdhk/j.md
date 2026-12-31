# ximan

ximan exists because curve hotspot on TLS certificates kept going wrong in our scripts.

ximan - curve hotspot for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m ximan sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.

## Questions

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
ximan [repair] certificate #1: intermediate certificates must be sent by the server; client
ximan [repair] certificate #2: clock skew on a client makes a fresh certificate look not-ye
ximan [pass] certificate #3: the subject CN is ignored by modern clients when a SAN exten
ximan [note] certificate #4: public certificate lifetimes are capped and keep getting sho
ximan [note] certificate #5: PEM bundles can hold certificates in any order, but servers 
ximan [repair] certificate #6: wildcards cover exactly one label, not sub-subdomains
ximan [repair] certificate #7: intermediate certificates must be sent by the server; client
ximan [repair] certificate #8: clock skew on a client makes a fresh certificate look not-ye
ximan [note] certificate #9: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
