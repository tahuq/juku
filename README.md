# kucip

Use kucip when you want dtend report on calendar files to fail loudly in CI instead of quietly in production.

Dtend report checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/juku/releases) and [wiki](https://github.com/tahuq/juku/wiki)

## Setup

```sh
npm install github:tahuq/juku
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx kucip sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N events |

## The problem

Edge cases drive this project. Example one: all-day events use DATE values, not midnight date-times. Example two: VTIMEZONE blocks can disagree with the current IANA rules.

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Common questions

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events.

## Example run

```
[FIXABLE] kucip event=1 all-day events use DATE values, not midnight date-times
[WARN] kucip event=2 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] kucip event=3 recurrence rules with time zones expand differently across D
[OK] kucip event=4 lines longer than 75 octets must be folded
[FIXABLE] kucip event=5 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] kucip event=6 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kucip only handles dtend report for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
