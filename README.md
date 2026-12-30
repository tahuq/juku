# gewaz

gewaz handles speed score for measured quantities with no configuration and no third-party packages.

gewaz - speed score for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/juku/releases) and [wiki](https://github.com/tahuq/juku/wiki)

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:tahuq/juku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gewaz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
gewaz [note] quantity #1: dimensionless ratios still need a stated base to compare
gewaz [note] quantity #2: the abbreviation m can mean metre or minute depending on con
gewaz [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
gewaz [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
gewaz [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
gewaz [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

gewaz only handles speed score for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
