# pehes

pehes checks DNS records for weight scorecard problems and prints a short, stable report you can diff in CI.

pehes - weight scorecard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx pehes sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
pehes [repair] record #1: wildcard records do not match names that exist with other ty
pehes [pass] record #2: TXT records longer than 255 bytes are split into several str
pehes [repair] record #3: trailing dots make a name absolute; without one it may be co
pehes [pass] record #4: a CNAME cannot coexist with other records at the same name
pehes [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
pehes [pass] record #6: TTLs are cached by resolvers, so lowering one takes effect o
pehes [note] record #7: wildcard records do not match names that exist with other ty
pehes [pass] record #8: TXT records longer than 255 bytes are split into several str
pehes [repair] record #9: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
