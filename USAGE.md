# Using nexom

This usage guide shows how to run nexom on Markdown files, from a one-off anchor diff check to a step in a CI job.

```sh
npx nexom input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N files |
| `--stdin` | read from standard input instead of a file |
