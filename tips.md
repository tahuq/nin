# hefis

I wrote hefis after the third time minimum rating in DNS records broke a release; it is one TypeScript file.

hefis - minimum rating for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx hefis sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
hefis [note] record #1: wildcard records do not match names that exist with other ty
hefis [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
hefis [note] record #3: a CNAME cannot coexist with other records at the same name
hefis [note] record #4: trailing dots make a name absolute; without one it may be co
hefis [repair] record #5: SPF allows at most 10 DNS lookups during evaluation
hefis [pass] record #6: TXT records longer than 255 bytes are split into several str
hefis [note] record #7: wildcard records do not match names that exist with other ty
hefis [note] record #8: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

hefis only handles minimum rating for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
