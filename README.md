# pofod

pofod exists because link rot on HTML pages kept going wrong in our scripts.

Link rot checks for HTML pages (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
npm install github:tahuq/pofod
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx pofod sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N pages |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

The lang attribute affects hyphenation and screen reader voice. That alone justifies a check. Add the fact that browsers repair broken markup differently than strict parsers.

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.
- Inline event handlers block a strict content security policy.
- A canonical link only helps when it points to a reachable page.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads pages incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page.

## Example run

```
[OK] pofod page=1 the lang attribute affects hyphenation and screen reader voi
[WARN] pofod page=2 browsers repair broken markup differently than strict parser
[FIXABLE] pofod page=3 heading levels are often skipped, which hurts navigation for
[WARN] pofod page=4 relative links resolve against the base element when one is 
[FIXABLE] pofod page=5 inline event handlers block a strict content security policy
[WARN] pofod page=6 a canonical link only helps when it points to a reachable pa
[WARN] pofod page=7 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- No release yet.
