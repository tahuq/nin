# nuduz

nuduz checks DNS records for hinfo overview problems and prints a short, stable report you can diff in CI.

nuduz - hinfo overview for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nin/releases) and [wiki](https://github.com/tahuq/nin/wiki)

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, a CNAME cannot coexist with other records at the same name.

## Running it

```sh
npx nuduz sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:tahuq/nin
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
nuduz [pass] record #1: SPF allows at most 10 DNS lookups during evaluation
nuduz [repair] record #2: a CNAME cannot coexist with other records at the same name
nuduz [repair] record #3: wildcard records do not match names that exist with other ty
nuduz [pass] record #4: TXT records longer than 255 bytes are split into several str
nuduz [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
nuduz [repair] record #6: trailing dots make a name absolute; without one it may be co
nuduz [note] record #7: SPF allows at most 10 DNS lookups during evaluation
nuduz [pass] record #8: a CNAME cannot coexist with other records at the same name
nuduz [note] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

nuduz only handles hinfo overview for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
