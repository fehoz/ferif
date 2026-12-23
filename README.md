# ferif

With a default limit of 1607 findings, this repository holds ferif, a dependency-free Python helper that makes hyphen split on text strings predictable.

ferif: compact text utility for hyphen split (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about hyphen split
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/ferif/releases) and [wiki](https://github.com/fehoz/ferif/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: grapheme clusters, not code points, are what users see as characters, and whitespace includes more than space and tab in Unicode.

## Usage

```sh
python -m ferif input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/ferif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
ferif: string 1: ok - grapheme clusters, not code points, are what users see as ch
ferif: string 2: fix - whitespace includes more than space and tab in Unicode
ferif: string 3: fix - case folding is not the same as lowercasing for some scripts
ferif: string 4: fix - the longest common subsequence is quadratic in time without 
ferif: string 5: warn - a similarity ratio needs a stated denominator to be comparab
ferif: string 6: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
ferif: string 7: warn - grapheme clusters, not code points, are what users see as ch
ferif: string 8: warn - whitespace includes more than space and tab in Unicode
ferif: string 9: warn - case folding is not the same as lowercasing for some scripts
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
