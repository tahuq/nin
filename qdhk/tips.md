# luheb

I wrote luheb after the third time crl grade in TLS certificates broke a release; it is one Python file.

luheb - crl grade for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

It is easy to assume this is solved. It is not: clock skew on a client makes a fresh certificate look not-yet-valid, while public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m luheb sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/tahuq/nin
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N certificates |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
luheb [pass] certificate #1: clock skew on a client makes a fresh certificate look not-ye
luheb [repair] certificate #2: public certificate lifetimes are capped and keep getting sho
luheb [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
luheb [pass] certificate #4: wildcards cover exactly one label, not sub-subdomains
luheb [note] certificate #5: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

luheb only handles crl grade for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
