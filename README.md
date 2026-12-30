# fevip

fevip validates HTML pages for form sort and reports problems in a stable, sortable format.

Form sort checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/pagod/releases) and [wiki](https://github.com/tahuq/pagod/wiki)

## Quick start

```sh
npx fevip sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Heading levels are often skipped, which hurts navigation for screen readers. That alone justifies a check. Add the fact that the lang attribute affects hyphenation and screen reader voice.

## Setup

```sh
npm install github:tahuq/pagod
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Inline event handlers block a strict content security policy.
- Browsers repair broken markup differently than strict parsers.
- A canonical link only helps when it points to a reachable page.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads pages incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Browsers repair broken markup differently than strict parsers. A canonical link only helps when it points to a reachable page. Relative links resolve against the base element when one is present.

## Example run

```
[FIXABLE] fevip page=1 heading levels are often skipped, which hurts navigation for
[FIXABLE] fevip page=2 the lang attribute affects hyphenation and screen reader voi
[WARN] fevip page=3 inline event handlers block a strict content security policy
[FIXABLE] fevip page=4 browsers repair broken markup differently than strict parser
[WARN] fevip page=5 a canonical link only helps when it points to a reachable pa
[FIXABLE] fevip page=6 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fevip only handles form sort for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
