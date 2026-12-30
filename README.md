# vobeb

vobeb handles peer stats for version strings with no configuration and no third-party packages.

vobeb - peer stats for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/juku/releases) and [wiki](https://github.com/tahuq/juku/wiki)

## Motivation

It is easy to assume this is solved. It is not: caret ranges treat 0.x versions differently from 1.x and above, while a leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:tahuq/juku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vobeb sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |

## What it catches

- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
vobeb [pass] version #1: caret ranges treat 0.x versions differently from 1.x and abo
vobeb [pass] version #2: a leading v is common in tags but not part of the semver gra
vobeb [pass] version #3: build metadata after + is ignored for precedence
vobeb [repair] version #4: leading zeros in numeric fields are invalid
vobeb [repair] version #5: pre-release versions sort before the release with the same c
vobeb [repair] version #6: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vobeb only handles peer stats for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
