# qobac

qobac checks CSV files for width report problems and prints a short, stable report you can diff in CI.

qobac: compact csv utility for width report (python)


## Links

- [Releases](https://github.com/fehoz/niqap/releases) and [wiki](https://github.com/fehoz/niqap/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/niqap
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qobac input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Excel adds a BOM and may use semicolons in some locales, and numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Mixed line endings appear when files are concatenated.
- Empty trailing columns change the field count per row.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
qobac: row 1: warn - Excel adds a BOM and may use semicolons in some locales
qobac: row 2: fix - numeric-looking IDs lose leading zeros when opened in spread
qobac: row 3: fix - header names often differ only in case, spaces or punctuatio
qobac: row 4: ok - mixed line endings appear when files are concatenated
qobac: row 5: ok - empty trailing columns change the field count per row
qobac: row 6: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
