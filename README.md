# roxaj

roxaj validates XML documents for dtd lint and reports problems in a stable, sortable format.

Dtd lint checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/pagod/releases) and [wiki](https://github.com/tahuq/pagod/wiki)

## The problem

Namespace prefixes are arbitrary; only the URI identifies the namespace. That alone justifies a check. Add the fact that an XML declaration's encoding must match the actual bytes.

## Setup

```sh
npm install github:tahuq/pagod
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx roxaj sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--no-output` | only the exit status matters |

## Checks

- External entities can read local files if the parser resolves them (XXE).
- CDATA sections and escaped text are equivalent after parsing.
- Whitespace between elements may or may not be significant.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Namespace prefixes are arbitrary; only the URI identifies the namespace. An XML declaration's encoding must match the actual bytes. External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[OK] roxaj element=1 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] roxaj element=2 an XML declaration's encoding must match the actual bytes
[FIXABLE] roxaj element=3 external entities can read local files if the parser resolve
[FIXABLE] roxaj element=4 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] roxaj element=5 whitespace between elements may or may not be significant
[FIXABLE] roxaj element=6 attribute order is not significant, so canonical form needs 
[WARN] roxaj element=7 namespace prefixes are arbitrary; only the URI identifies th
[WARN] roxaj element=8 an XML declaration's encoding must match the actual bytes
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
