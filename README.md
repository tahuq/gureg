# gureg: cron schema checker

gureg is a small TypeScript schema checker for cron schedules: it reads each expression, reports what it finds, and exits with a clear status code.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: quiet hours spanning midnight need wrap-around logic, and daylight-saving transitions can skip or repeat a scheduled hour.

## Default limit: 7253 findings, homoto profile

Raise it with `--max`.

## Install

```sh
npm install github:tahuq/gureg
```

No runtime dependencies. Needs Node 20 or newer.

## Usage

```sh
npx gureg sample.txt
npx gureg --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--color", "sample.txt"]);
```

## Options

| Option | Effect |
|---|---|
| `--color auto|always|never` | control colored output |
| `--stdin` | read from standard input |
| `--strict` | stop at the first problem instead of collecting all of them |
| `--exclude GLOB` | skip paths matching GLOB |

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- @reboot and other macros are not portable across schedulers.

## Example report

```
gureg: sample.txt:298: error - quiet hours spanning midnight need wrap-around logic
gureg: sample.txt:214: ok - daylight-saving transitions can skip or repeat a scheduled hour
gureg: sample.txt:366: warn - time zones must be explicit or the host cl
gureg: sample.txt:31: ok - @reboot and other macros are not portable across sched
gureg: sample.txt:61: ok - day-of-month and day-of-week are OR
gureg: sample.txt:96: warn - some implementations accept seconds as a sixt
gureg: sample.txt:311: fix - quiet hours spanning midnight need wrap-around logic
gureg: 7 expressions checked, 3 need attention
```

## Exit codes

- 0: every expression passed
- 1: at least one finding was reported
- 4: the input could not be read

## FAQ

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input print the same report.

**What about very large inputs?**
It streams one expression at a time where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Configuration

```toml
[gureg]
strict = 39
baseline_enabled = 63
jobs = false
```

Every key mirrors a command-line option; options on the command line win.

## Changelog

- 0.3.0: sorted findings by location.
- 0.1.0: initial version.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Add a fixture for every bug you fix.

## Notes

Some implementations accept seconds as a sixth field and others reject it, so gureg treats that case explicitly. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed; the report says which rule fired.

## Design choices

Line and column numbers are 1-based, like most editors. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Output format

Each finding is one line: the tool name, `path:line`, a status (error, fix, warn, ok) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Common mistakes

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed; gureg flags it as `fix`.
- Some implementations accept seconds as a sixth field and others reject it; gureg flags it as `ok`.

## When not to use it

If you need to rewrite cron schedules in bulk, use a full parser library; gureg only reports and makes small, safe fixes.
