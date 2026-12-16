# nexom

nexom is a small TypeScript tool for anchor diff on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

nexom: compact md utility for anchor diff (typescript)


## Links

- [Releases](https://github.com/fehoz/nexom/releases) and [wiki](https://github.com/fehoz/nexom/wiki)

## Why

Two details cause most bugs here. First, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Second, fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:fehoz/nexom
```

No runtime dependencies. Tested with Node 20+.

## Usage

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

## Edge cases it handles

- Trailing double spaces create hard line breaks that editors often strip.
- HTML blocks inside Markdown switch the parser into a different mode.
- Setext headings (underlined with === or ---) are easy to miss with a regex.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
nexom: file 1: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
nexom: file 2: ok - fenced code blocks can use backticks or tildes, and the fenc
nexom: file 3: fix - trailing double spaces create hard line breaks that editors 
nexom: file 4: warn - HTML blocks inside Markdown switch the parser into a differe
nexom: file 5: fix - setext headings (underlined with === or ---) are easy to mis
nexom: file 6: warn - heading anchors differ between renderers when titles contain
nexom: file 7: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.
