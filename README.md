# xocel

A tiny TypeScript checker: snowflake diff for UUIDs and IDs, readable in one sitting.

Snowflake diff checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about snowflake diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/xocel/releases) and [wiki](https://github.com/tahuq/xocel/wiki)

## Quick start

```sh
npx xocel sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: the nil UUID (all zeros) often slips through validation; and separately, byte order of UUIDs differs in some Microsoft formats.

## Setup

```sh
npm install github:tahuq/xocel
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- ULIDs use Crockford base32 and sort lexically by time.
- UUID version 7 is time-ordered, version 4 is random.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N identifiers |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[OK] xocel identifier=1 the nil UUID (all zeros) often slips through validation
[WARN] xocel identifier=2 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] xocel identifier=3 uppercase and lowercase hex forms denote the same UUID
[WARN] xocel identifier=4 ULIDs use Crockford base32 and sort lexically by time
[WARN] xocel identifier=5 UUID version 7 is time-ordered, version 4 is random
[OK] xocel identifier=6 some systems store UUIDs with braces or without hyphens
[WARN] xocel identifier=7 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
