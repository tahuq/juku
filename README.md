# dutig

This repository holds dutig, a dependency-free TypeScript helper that makes secret count on environment files predictable.

dutig: compact env utility for secret count (typescript)


## Links

- [Releases](https://github.com/tahuq/juku/releases) and [wiki](https://github.com/tahuq/juku/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: secrets end up in .env files that get committed, and variable expansion like ${VAR} is loader-specific.

## Usage

```sh
npx dutig input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Duplicate keys silently override earlier ones.
- Export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:tahuq/juku
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping.

## Example report

```
dutig: variable 1: fix - secrets end up in .env files that get committed
dutig: variable 2: ok - variable expansion like ${VAR} is loader-specific
dutig: variable 3: ok - multi-line values need quotes and are often mishandled
dutig: variable 4: fix - duplicate keys silently override earlier ones
dutig: variable 5: warn - export prefixes are accepted by some loaders and not others
dutig: variable 6: fix - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

dutig only handles secret count for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
