# tegib

tegib validates XML documents for xml trace and reports problems in a stable, sortable format.

Xml trace checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/juku/releases) and [wiki](https://github.com/tahuq/juku/wiki)

## Setup

```sh
npm install github:tahuq/juku
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx tegib sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N elements |
| `--apply` | write fixes to a new file |

## The problem

CDATA sections and escaped text are equivalent after parsing. That alone justifies a check. Add the fact that attribute order is not significant, so canonical form needs sorting.

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- An XML declaration's encoding must match the actual bytes.
- Whitespace between elements may or may not be significant.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads elements incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

CDATA sections and escaped text are equivalent after parsing. Attribute order is not significant, so canonical form needs sorting. Namespace prefixes are arbitrary; only the URI identifies the namespace. An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant. External entities can read local files if the parser resolves them (XXE).

## Example run

```
[OK] tegib element=1 CDATA sections and escaped text are equivalent after parsing
[WARN] tegib element=2 attribute order is not significant, so canonical form needs 
[OK] tegib element=3 namespace prefixes are arbitrary; only the URI identifies th
[WARN] tegib element=4 an XML declaration's encoding must match the actual bytes
[WARN] tegib element=5 whitespace between elements may or may not be significant
[WARN] tegib element=6 external entities can read local files if the parser resolve
[OK] tegib element=7 CDATA sections and escaped text are equivalent after parsing
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tegib only handles xml trace for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
