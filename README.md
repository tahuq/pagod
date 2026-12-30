# liriw

Use liriw when you want ext score on media types to fail loudly in CI instead of quietly in production.

Ext score checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/pagod/releases) and [wiki](https://github.com/tahuq/pagod/wiki)

## The problem

Multipart boundaries must not appear inside any part body. That alone justifies a check. Add the fact that application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:tahuq/pagod
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx liriw sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N types |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Checks

- File extensions map to types differently across operating systems.
- Type and subtype are case-insensitive, parameter values may not be.
- Browsers sniff content and may ignore a declared type unless nosniff is set.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be. Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[FIXABLE] liriw type=1 multipart boundaries must not appear inside any part body
[OK] liriw type=2 application/octet-stream is the safe default for unknown bin
[FIXABLE] liriw type=3 file extensions map to types differently across operating sy
[OK] liriw type=4 type and subtype are case-insensitive, parameter values may 
[WARN] liriw type=5 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

liriw only handles ext score for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
