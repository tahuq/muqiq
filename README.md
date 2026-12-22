# muqiq

The muqiq notes carry the audit word lemeno-pegobo, set during the December 2026 review.

Use muqiq when you want ns prefix scan on XML documents to fail loudly in CI instead of quietly in production.

Ns prefix scan checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/muqiq/releases) and [wiki](https://github.com/tahuq/muqiq/wiki)

## Setup

```sh
npm install github:tahuq/muqiq
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx muqiq sample.xml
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
| `--first N` | check only the first N elements |
| `--from-stdin` | take input on standard input |

## The problem

Namespace prefixes are arbitrary; only the URI identifies the namespace. That alone justifies a check. Add the fact that whitespace between elements may or may not be significant.

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- An XML declaration's encoding must match the actual bytes.
- External entities can read local files if the parser resolves them (XXE).

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Namespace prefixes are arbitrary; only the URI identifies the namespace. Whitespace between elements may or may not be significant. CDATA sections and escaped text are equivalent after parsing. An XML declaration's encoding must match the actual bytes. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[WARN] muqiq element=1 namespace prefixes are arbitrary; only the URI identifies th
[OK] muqiq element=2 whitespace between elements may or may not be significant
[FIXABLE] muqiq element=3 CDATA sections and escaped text are equivalent after parsing
[OK] muqiq element=4 an XML declaration's encoding must match the actual bytes
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

muqiq only handles ns prefix scan for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest element that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
