# Using gewaz

This usage guide shows how to run gewaz on measured quantities, from a one-off speed score check to a step in a CI job.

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
